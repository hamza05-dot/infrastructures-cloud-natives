# Compte rendu — TP05 : Neutron, isoler des instances privées derrière un bastion

> **Cours :** Infrastructures Cloud Natives · **Étudiant :** Arfaoui Hamza · **Groupe :** ING-4-CIM-C
> **Projet :** `demo` · **Environnement :** DevStack sur EC2 (compte `demo`)

**Fichier complet :** [`cr-lab05-cim-j-c-arfaoui_hamza.docx`](cr-lab05-cim-j-c-arfaoui_hamza.docx) · **Énoncé :** [`TP/lab05`](../../TP/lab05/README.md)

> **État :** commandes rédigées ; captures et réponses aux questions encore à compléter (marquées *à rédiger*).

---

## Topologie cible

| Objet | Valeur |
|---|---|
| `net-front` / `subnet-front` | `10.10.10.0/24`, passerelle `.1`, pool `.100 → .200`, DNS `8.8.8.8` |
| `net-private` / `subnet-private` | `10.20.20.0/24`, passerelle `.1`, pool `.100 → .200`, DNS `8.8.8.8` |
| `router-lab05` | passerelle sur `public`, interfaces sur `subnet-front` et `subnet-private` |
| `vm-front` (bastion) | `net-front` + IP flottante, groupe `sg-front` |
| `vm-private` | port fixe `10.20.20.10`, groupe `sg-private` |

## Partie 1 — Explorer les réseaux existants

```bash
source ~/devstack/openrc demo demo
openstack network list
openstack network list --external
openstack network show public -c name -c router:external -c mtu -c subnets
openstack subnet list
openstack router list
```

- **Q1.1** — *à rédiger* : réseau external et plage de son sous-réseau IPv4.
- **Q1.2** — *à rédiger* : `public` est-il provider ou tenant ? Création possible avec `demo` ?

## Partie 2 — Créer le réseau exposé

```bash
openstack network create net-front
openstack subnet create subnet-front \
  --network net-front --subnet-range 10.10.10.0/24 \
  --gateway 10.10.10.1 \
  --allocation-pool start=10.10.10.100,end=10.10.10.200 \
  --dns-nameserver 8.8.8.8 --dhcp

openstack subnet show subnet-front -c cidr -c gateway_ip -c allocation_pools -c enable_dhcp -c dns_nameservers
openstack port list --network net-front --long
```

- **Q2.1** — *à rédiger* : rôle de l'allocation pool ; adresses jamais attribuées automatiquement.

## Partie 3 — Accès externe via un routeur

```bash
openstack router create router-lab05
openstack router set router-lab05 --external-gateway public
openstack router add subnet router-lab05 subnet-front
openstack router show router-lab05 -c external_gateway_info -c interfaces_info
openstack port list --router router-lab05 --long
```

- **Q3.1** — *à rédiger* : IP du routeur sur `public` et sur `subnet-front` ; pourquoi = passerelle.
- **Q3.2** — *à rédiger* : `enable_snat` : rôle du SNAT ; accès entrant possible avec le seul SNAT ?

## Partie 4 — Réseau privé relié au routeur

```bash
openstack network create net-private
openstack subnet create subnet-private \
  --network net-private --subnet-range 10.20.20.0/24 \
  --gateway 10.20.20.1 \
  --allocation-pool start=10.20.20.100,end=10.20.20.200 \
  --dns-nameserver 8.8.8.8 --dhcp
openstack router add subnet router-lab05 subnet-private
openstack port list --router router-lab05 --long
```

- **Q4.1** — *à rédiger* : objet qui permet le trafic entre les deux réseaux ; nombre d'interfaces internes.
- **Q4.2** — *à rédiger* : trafic sortant / entrant pour `vm-private`.

## Partie 5 — Lancer les instances (groupe `default`)

```bash
# 5.1 Paire de clés
ssh-keygen -t rsa -b 2048 -f ~/.ssh/lab05 -N ""
openstack keypair create --public-key ~/.ssh/lab05.pub lab05-key

# 5.2 Port à adresse fixe (hors allocation pool)
openstack port create port-private --network net-private \
  --fixed-ip subnet=subnet-private,ip-address=10.20.20.10
openstack port show port-private -c fixed_ips -c status -c device_owner -c device_id

# 5.3 Instances
IMAGE=$(openstack image list --public -f value -c Name | grep cirros)
openstack server create vm-front --image "$IMAGE" --flavor m1.tiny \
  --network net-front --key-name lab05-key --wait
openstack server create vm-private --image "$IMAGE" --flavor m1.tiny \
  --port port-private --key-name lab05-key --wait
openstack server list

# 5.4 IP flottante pour le bastion
FIP_FRONT=$(openstack floating ip create public --description lab05 -f value -c floating_ip_address)
openstack server add floating ip vm-front $FIP_FRONT

# 5.5 Premiers tests
ping -c 3 -W 2 $FIP_FRONT
ssh -o ConnectTimeout=5 -i ~/.ssh/lab05 cirros@$FIP_FRONT
```

- **Q5.1** — *à rédiger* : ping / SSH fonctionnent-ils ? Règles du groupe `default` et pourquoi elles bloquent.

## Partie 6 — Groupes de sécurité

### 6.1 `sg-front`

```bash
openstack security group create sg-front --description "Front: public access"
openstack security group rule create sg-front --ingress --protocol icmp --remote-ip 0.0.0.0/0
openstack security group rule create sg-front --ingress --protocol tcp --dst-port 22 --remote-ip 0.0.0.0/0
openstack security group rule create sg-front --ingress --protocol tcp --dst-port 80 --remote-ip 0.0.0.0/0
```

- **Q6.1** — *à rédiger* : justification des règles ; règle à restreindre en production.

### 6.2 `sg-private`

```bash
openstack security group create sg-private --description "Private: access from front only"
openstack security group rule create sg-private --ingress --protocol tcp --dst-port 22 --remote-group sg-front
openstack security group rule create sg-private --ingress --protocol icmp --remote-ip 10.10.10.0/24
```

- **Q6.2** — *à rédiger* : règles non créées par moi (egress par défaut) et ce qu'elles permettent.
- **Q6.3** — *à rédiger* : `--remote-ip` vs `--remote-group` ; `vm-test` (groupe `default`) vers `vm-private`.

### 6.3 Attacher les groupes

```bash
# Méthode 1 — sur l'instance
openstack server add security group vm-front sg-front
openstack server remove security group vm-front default
# Méthode 2 — sur le port
openstack port set port-private --no-security-group --security-group sg-private
```

### 6.4 Matrice d'accès

```bash
ssh -J cirros@$FIP_FRONT cirros@10.20.20.10   # rebond via le bastion
```

| # | Depuis | Vers | Protocole | Résultat | Règle ou objet responsable |
|---|---|---|---|---|---|
| 1 | Hôte EC2 | vm-front (IP flottante) | ICMP | *à compléter* | *à expliquer* |
| 2 | Hôte EC2 | vm-front (IP flottante) | SSH | *à compléter* | *à expliquer* |
| 3 | vm-front | vm-private | ICMP | *à compléter* | *à expliquer* |
| 4 | vm-front | vm-private | SSH | *à compléter* | *à expliquer* |
| 5 | Hôte EC2 | vm-private (10.20.20.10) | ICMP | *à compléter* | *à expliquer* |
| 6 | vm-private | 172.24.4.1 | ICMP | *à compléter* | *à expliquer* |
| 7 | vm-private | vm-front (IP privée) | ICMP | *à compléter* | *à expliquer* |

- **Q6.4** — *à rédiger* : trafic de retour des lignes 4 et 6 ; signification de « stateful ».

### 6.5 Pour aller plus loin (facultatif)

- **Q6.5** — Modification à chaud (HTTP) : *à rédiger* (faut-il redémarrer l'instance ?).
- **Q6.6** — Moindre privilège (IP flottante sur `vm-private`) : *à rédiger* (qu'est-ce qui protège `vm-private` ?).

## Partie 7 — Nettoyage

```bash
cd ~
wget -O purge_all.sh https://raw.githubusercontent.com/maymounabensaid/cloud-native-infra-labs/main/lab05/purge_all.sh
chmod +x purge_all.sh
./purge_all.sh          # simulation
./purge_all.sh --yes    # suppression réelle
eval $(ssh-agent -k)
```

Seuls les objets créés par DevStack (`public`, `private`, `shared`, `router1`, groupe `default`) subsistent.
