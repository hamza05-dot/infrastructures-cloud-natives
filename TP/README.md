# TP — Travaux pratiques

Travaux pratiques du cours **Infrastructures Cloud Natives**, réalisés sur un cloud privé **OpenStack** (DevStack sur AWS EC2), puis Kubernetes (k3s).

## Liste des TP

| TP | Thème | Outils |
|---|---|---|
| [TP01](lab01/) | Déploiement et exploration d'une infrastructure OpenStack | DevStack, Horizon, CLI `openstack`, AWS EC2 |
| [TP02](lab02/) | Keystone : identité, projets et contrôle d'accès | Keystone, CLI `openstack`, `curl`, `clouds.yaml` |
| [TP03](lab03/) | Compute & Images : Nova et Glance | Nova, Glance, cloud-init, libvirt / KVM |
| [TP04](lab04/) | Services de stockage : Cinder et Swift | Cinder, Swift, cinder-backup, nginx, cloud-init |
| [TP05](lab05/) | Neutron : isoler des instances privées derrière un bastion | Neutron, groupes de sécurité, SSH par rebond |
| [TP06](lab06/) | Infrastructure as Code : provisionner OpenStack avec OpenTofu | OpenTofu (HCL), provider OpenStack, `clouds.yaml` |
| [TP07](lab07/) | Un cluster Kubernetes (k3s) sur OpenStack | Nova, Neutron, k3s, `kubectl`, OpenTofu |
| [TP08](lab08/) | Kubernetes sur OpenStack : déployer, faire évoluer et observer une application | k3s, `kubectl`, OpenTofu, application Guestbook (frontend + Redis) |
| [TP09](lab09/) | Du code au déploiement : conteneurs, registre et déploiement continu | Docker, registre privé, k3s, Cinder, OpenTofu |
| TP10 | OpenStack multi-nœuds et équilibrage de charge | DevStack, Octavia, k3s *(à venir)* |
| Projet | Mini-projet de synthèse : plateforme cloud native de bout en bout | OpenTofu, k3s, supervision *(à venir)* |

## Ressources communes

Le dossier [`common/`](common/README.md) regroupe les scripts et guides partagés : configuration SSH, remise en état après redémarrage, purge des ressources.

## Progression

- [ ] TP01 · [x] TP02 · [ ] TP03 · [x] TP04 · [x] TP05

Comptes rendus disponibles : [TP02](../Compte_rendu/lab02/README.md) · [TP04](../Compte_rendu/lab04/README.md) · [TP05](../Compte_rendu/lab05/README.md) — voir [`Compte_rendu/`](../Compte_rendu/README.md).
- [ ] TP06 · [ ] TP07 · [ ] TP08 · [ ] TP09 · [ ] TP10 · [ ] Projet

## Fil conducteur

```text
Infrastructure (TP01–05)  →  Automatisation (TP06)  →  Orchestration (TP07–09)  →  Observabilité (TP08–09)
```
