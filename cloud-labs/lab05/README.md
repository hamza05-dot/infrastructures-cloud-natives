# Lab 05 — Neutron : isoler des instances privées derrière un bastion


**Nom :** Arfaoui Hamza     **Groupe :** ING-4-CIM-C

**Projet :** demo     **Environnement :** DevStack sur EC2 (compte demo)

## Partie 1 — Explorer les réseaux existants

J'ai chargé l'environnement avec le compte demo puis listé les objets réseau créés par DevStack :

```bash
source ~/devstack/openrc demo demo
openstack network list
openstack network list --external
openstack network show public -c name -c router:external -c mtu -c subnets
openstack subnet list
openstack router list
```

![Capture 1](images/lab05-01.png)

![Capture 2](images/lab05-02.png)

**Q1.1 —** Le réseau externe est public (router:external = True). Son sous-réseau IPv4 est public-subnet en 172.24.4.0/24 (passerelle 172.24.4.1, valeur par défaut de DevStack) ; il existe aussi un sous-réseau IPv6 (ipv6-public-subnet).

**Q1.2 —** public est un réseau provider, pas un réseau tenant : il est créé par l'administrateur à l'installation, il est lié au réseau physique (br-ex) et marqué external. Avec le compte demo je ne peux pas en créer un : les attributs provider et router:external sont réservés à l'admin par la policy de Neutron (erreur 403).

## Partie 2 — Créer le réseau exposé

### 2.1 Réseau et sous-réseau

J'ai créé net-front et subnet-front (10.10.10.0/24, passerelle .1, pool .100 → .200, DNS 8.8.8.8, DHCP activé) :

```bash
openstack network create net-front
openstack subnet create subnet-front \
  --network net-front --subnet-range 10.10.10.0/24 \
  --gateway 10.10.10.1 \
  --allocation-pool start=10.10.10.100,end=10.10.10.200 \
  --dns-nameserver 8.8.8.8 --dhcp
```

Vérification :

```bash
openstack subnet show subnet-front -c cidr -c gateway_ip -c allocation_pools -c enable_dhcp -c dns_nameservers
openstack port list --network net-front --long
```

![Capture 3](images/lab05-03.png)

![Capture 4](images/lab05-04.png)

![Capture 5](images/lab05-05.png)

**Q2.1 —** L'allocation pool est la plage d'adresses (ici .100 à .200) que le DHCP de Neutron peut attribuer automatiquement aux ports. Ne sont jamais attribuées automatiquement : l'adresse réseau (.0), la passerelle (.1), les adresses .2 à .99 et .201 à .254, et le broadcast (.255). On peut les utiliser en adresse fixe : c'est ce que je fais avec 10.20.20.10 pour port-private.

## Partie 3 — Donner un accès externe au réseau exposé via un routeur

J'ai créé le routeur router-lab05, défini sa passerelle sur public et raccordé subnet-front :

```bash
openstack router create router-lab05
openstack router set router-lab05 --external-gateway public
openstack router add subnet router-lab05 subnet-front
openstack router show router-lab05 -c external_gateway_info -c interfaces_info
openstack port list --router router-lab05 --long
```

![Capture 6](images/lab05-06.png)

![Capture 7](images/lab05-07.png)

**Q3.1 —** Sur subnet-front, le routeur a l'adresse 10.10.10.1. Sur public, il a l'adresse 172.24.4.224 (visible dans external_gateway_info, avec aussi 2001:db8::17e en IPv6). 10.10.10.1 est la passerelle du sous-réseau : les instances l'utilisent comme route par défaut, donc l'interface du routeur doit avoir exactement cette adresse.

**Q3.2 —** enable_snat = True : le routeur remplace l'adresse source des instances privées par sa propre adresse sur public pour le trafic sortant, ce qui leur donne accès à l'extérieur. Avec le seul SNAT, l'accès entrant n'est pas possible : il n'existe aucune correspondance pour une connexion initiée de l'extérieur. Il faut une IP flottante (DNAT/NAT 1:1) ou une redirection de port.

## Partie 4 — Créer le réseau privé et le relier au routeur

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

![Capture 8](images/lab05-08.png)

![Capture 9](images/lab05-09.png)

![Capture 10](images/lab05-10.png)

**Q4.1 —** C'est le routeur router-lab05 qui permet le trafic entre net-front et net-private. Il a 2 interfaces internes (une par sous-réseau : 10.10.10.1 et 10.20.20.1) en plus de sa passerelle externe sur public.

**Q4.2 —** Sortant : oui, vm-private peut joindre l'extérieur, car sa passerelle 10.20.20.1 est le routeur qui fait du SNAT vers public (et le groupe de sécurité autorise l'egress). Entrant : non, personne ne peut initier une connexion vers vm-private, car elle n'a pas d'IP flottante et le réseau 10.20.20.0/24 n'est pas routé depuis l'extérieur.

## Partie 5 — Lancer les instances (avec le groupe de sécurité par défaut)

### 5.1 Paire de clés

```bash
ssh-keygen -t rsa -b 2048 -f ~/.ssh/lab05 -N ""
openstack keypair create --public-key ~/.ssh/lab05.pub lab05-key
```

![Capture 11](images/lab05-11.png)

### 5.2 Port à adresse fixe pour vm-private

J'ai créé le port port-private avec l'adresse 10.20.20.10, choisie hors de l'allocation pool :

```bash
openstack port create port-private --network net-private \
  --fixed-ip subnet=subnet-private,ip-address=10.20.20.10
openstack port show port-private -c fixed_ips -c status -c device_owner -c device_id
```

![Capture 12](images/lab05-12.png)

![Capture 13](images/lab05-13.png)

### 5.3 Instances

```bash
IMAGE=$(openstack image list --public -f value -c Name | grep cirros)
openstack server create vm-front --image "$IMAGE" --flavor m1.tiny \
  --network net-front --key-name lab05-key --wait
openstack server create vm-private --image "$IMAGE" --flavor m1.tiny \
  --port port-private --key-name lab05-key --wait
openstack server list
```

![Capture 14](images/lab05-14.png)

![Capture 15](images/lab05-15.png)

![Capture 16](images/lab05-16.png)

### 5.4 IP flottante pour le bastion

```bash
FIP_FRONT=$(openstack floating ip create public --description lab05 -f value -c floating_ip_address)
echo $FIP_FRONT
openstack server add floating ip vm-front $FIP_FRONT
```

![Capture 17](images/lab05-17.png)

### 5.5 Premiers tests

```bash
ping -c 3 -W 2 $FIP_FRONT
ssh -o ConnectTimeout=5 -i ~/.ssh/lab05 cirros@$FIP_FRONT
```

![Capture 18](images/lab05-18.png)

**Q5.1 —** Non : le ping et le SSH vers l'IP flottante échouent (timeout). Le groupe default contient seulement des règles egress (tout autorisé en IPv4 et IPv6) et des règles ingress qui n'autorisent que le trafic venant d'instances du même groupe default. L'hôte EC2 n'en fait pas partie et Neutron refuse par défaut tout ingress non autorisé : les paquets sont donc bloqués.

![Capture 19](images/lab05-19.png)

## Partie 6 — Créer et attacher les groupes de sécurité

### 6.1 Groupe de sécurité du réseau exposé

```bash
openstack security group create sg-front --description "Front: public access"
openstack security group rule create sg-front --ingress --protocol icmp --remote-ip 0.0.0.0/0
openstack security group rule create sg-front --ingress --protocol tcp --dst-port 22 --remote-ip 0.0.0.0/0
openstack security group rule create sg-front --ingress --protocol tcp --dst-port 80 --remote-ip 0.0.0.0/0
openstack security group rule list sg-front
```

![Capture 20](images/lab05-20.png)

![Capture 21](images/lab05-21.png)

![Capture 22](images/lab05-22.png)

![Capture 23](images/lab05-23.png)

![Capture 24](images/lab05-24.png)

**Q6.1 —** ICMP permet de tester la connectivité (ping), TCP 22 permet l'administration par SSH du bastion et TCP 80 expose le service web. En production, il faut restreindre la règle SSH (22) : au lieu de 0.0.0.0/0, autoriser seulement l'IP ou le réseau d'administration (par exemple --remote-ip <IP>/32 ou le CIDR du VPN). Une règle ne se modifie pas : on supprime l'ancienne et on crée la nouvelle.

### 6.2 Groupe de sécurité du réseau privé

```bash
openstack security group create sg-private --description "Private: access from front only"
openstack security group rule create sg-private --ingress --protocol tcp --dst-port 22 --remote-group sg-front
openstack security group rule create sg-private --ingress --protocol icmp --remote-ip 10.10.10.0/24
openstack security group rule list sg-private
```

![Capture 25](images/lab05-25.png)

![Capture 26](images/lab05-26.png)

![Capture 27](images/lab05-27.png)

![Capture 28](images/lab05-28.png)

**Q6.2 —** Ce sont les deux règles egress créées automatiquement par Neutron à la création du groupe : une pour IPv4 (0.0.0.0/0) et une pour IPv6 (::/0). Elles autorisent tout le trafic sortant des instances du groupe.

**Q6.3 —** --remote-ip filtre selon l'adresse source (un CIDR) : c'est la règle qui compte, quelle que soit l'instance. --remote-group filtre selon l'appartenance au groupe de sécurité : toutes les instances du groupe sont autorisées, même si leurs IP changent. Depuis vm-test (groupe default) vers vm-private : le SSH est refusé, car vm-test n'est pas dans sg-front. L'ICMP n'est accepté que si l'IP de vm-test est dans 10.10.10.0/24 ; sinon il est refusé aussi.

### 6.3 Attacher les groupes de sécurité

Méthode 1 — sur l'instance (vm-front) :

```bash
openstack server add security group vm-front sg-front
openstack server remove security group vm-front default
openstack server show vm-front -c security_groups
```

Méthode 2 — sur le port (vm-private) :

```bash
openstack port set port-private --no-security-group --security-group sg-private
openstack port show port-private -c security_group_ids -c fixed_ips
```

![Capture 29](images/lab05-29.png)

![Capture 30](images/lab05-30.png)

### 6.4 Tester la matrice d'accès

**a) Depuis l'hôte EC2 — accès au bastion**

```bash
ping -c 3 $FIP_FRONT
ssh -i ~/.ssh/lab05 cirros@$FIP_FRONT
ping -c 3 10.20.20.10      # depuis vm-front
```

![Capture 31](images/lab05-31.png)

**b) Depuis l'hôte EC2 — accès direct à vm-private**

```bash
ping -c 3 -W 2 10.20.20.10
```

![Capture 32](images/lab05-32.png)

**c) Rebond (ProxyJump) via le bastion vers vm-private**

```bash
eval $(ssh-agent)
ssh-add ~/.ssh/lab05
ssh -J cirros@$FIP_FRONT cirros@10.20.20.10
```

![Capture 33](images/lab05-33.png)

Depuis vm-private (connecté par rebond) :

```bash
ping -c 3 10.10.10.1       # passerelle du réseau exposé
ping -c 3 172.24.4.1       # côté réseau externe (br-ex)
ping -c 3 <IP-vm-front>
```

> [ Capture d'écran : pings depuis vm-private ]

**Tableau récapitulatif de la matrice d'accès**

| # | Depuis | Vers | Protocole | Résultat | Règle ou objet responsable |
|---|---|---|---|---|---|
| 1 | Hôte EC2 | vm-front (IP flottante) | ICMP | Oui | Règle ICMP de sg-front (ingress, 0.0.0.0/0) et IP flottante portée par le routeur. |
| 2 | Hôte EC2 | vm-front (IP flottante) | SSH | Oui | Règle TCP 22 de sg-front (0.0.0.0/0) et IP flottante. |
| 3 | vm-front | vm-private | ICMP | Oui | Règle ICMP de sg-private (source 10.10.10.0/24, réseau de vm-front) ; routage par router-lab05. |
| 4 | vm-front | vm-private | SSH | Oui | Règle TCP 22 de sg-private avec --remote-group sg-front (vm-front en fait partie) ; retour autorisé (stateful). |
| 5 | Hôte EC2 | vm-private (10.20.20.10) | ICMP | Non | 100 % de perte (capture) : aucune route ni IP flottante vers 10.20.20.0/24, le réseau privé est invisible depuis l'extérieur ; de plus sg-private n'accepte l'ICMP que depuis 10.10.10.0/24. |
| 6 | vm-private | 172.24.4.1 | ICMP | Oui | Règle egress par défaut (tout autorisé) et SNAT de router-lab05 vers public ; la réponse revient car le groupe est stateful. |
| 7 | vm-private | vm-front (IP privée) | ICMP | Oui | Egress libre de sg-private et règle ICMP de sg-front (0.0.0.0/0), via router-lab05. |

**Q6.4 —** Pour la ligne 4 (SSH vers vm-private) et la ligne 6 (ping vers 172.24.4.1), aucune règle ingress n'est écrite pour les réponses. Elles passent quand même car les groupes de sécurité sont stateful : Neutron suit l'état des connexions et autorise automatiquement le trafic de retour d'une connexion déjà autorisée dans l'autre sens.

### 6.5 Pour aller plus loin (facultatif)

**Q6.5 — Modification à chaud (HTTP).**

```bash
while true; do echo -e "HTTP/1.0 200 OK\r\n\r\nHello from vm-front" | sudo nc -l -p 80; done &
curl http://$FIP_FRONT
openstack security group rule list sg-front
openstack security group rule delete <ID>
```

![Capture 34](images/lab05-34.png)

![Capture 35](images/lab05-35.png)

![Capture 36](images/lab05-36.png)

![Capture 37](images/lab05-37.png)

![Capture 38](images/lab05-38.png)

Non, il n'est pas nécessaire de redémarrer l'instance. Les règles d'un groupe de sécurité sont appliquées dynamiquement sur le port : après la suppression de la règle du port 80, le curl n'aboutit plus (timeout), sans toucher à vm-front.

**Q6.6 — Moindre privilège.**

```bash
FIP_PRIV=$(openstack floating ip create public --description lab05 -f value -c floating_ip_address)
openstack server add floating ip vm-private $FIP_PRIV
ping -c 3 -W 2 $FIP_PRIV
ssh -o ConnectTimeout=5 -i ~/.ssh/lab05 cirros@$FIP_PRIV
openstack server remove floating ip vm-private $FIP_PRIV
openstack floating ip delete $FIP_PRIV
```

![Capture 39](images/lab05-39.png)

Non, cela ne fonctionne pas : le ping et le SSH vers l'IP flottante de vm-private échouent. L'IP flottante ne donne que la route et le NAT ; c'est le groupe sg-private qui protège vm-private : il n'accepte le SSH que depuis sg-front et l'ICMP que depuis 10.10.10.0/24. L'hôte EC2 n'est dans aucun des deux.

## Partie 7 — Nettoyage

```bash
cd ~
wget -O purge_all.sh https://raw.githubusercontent.com/maymounabensaid/cloud-native-infra-labs/main/lab05/purge_all.sh
chmod +x purge_all.sh
./purge_all.sh          # simulation
./purge_all.sh --yes    # suppression réelle
eval $(ssh-agent -k)
```

> [ Capture d'écran : sortie de ./purge_all.sh --yes et ressources restantes ]

Seuls les objets créés par DevStack (public, private, shared, router1, groupe default) subsistent.
