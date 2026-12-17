# Cours — Infrastructures Cloud Natives

Supports de cours du module, convertis en fiches Markdown avec leurs schémas.

**Dossier Google Drive :** [Course-Materials](https://drive.google.com/drive/folders/1HLHijABJN8fci2uUMZawxAXWsjJ-VueC)

## Chapitres

| Chapitre | Titre | Fiche | TP associé(s) |
|:--:|---|---|---|
| 1 | Fondations du cloud natif | [01-fondations-cloud-natif](01-fondations-cloud-natif/README.md) | — |
| 2 | Infrastructure IaaS et provisionnement avec OpenStack | [02-iaas-openstack](02-iaas-openstack/README.md) | [TP01](../TP/lab01/README.md) |
| 3 | Keystone : identité et contrôle d'accès | [03-keystone](03-keystone/README.md) | [TP02](../TP/lab02/README.md) |
| 4 | *(à ajouter)* | — | TP03 (?) |
| 5 | *(à ajouter)* | — | TP04 (?) |
| 6 | OpenStack Neutron : architecture, SDN et réseau cloud | [06-neutron](06-neutron/README.md) | [TP05](../TP/lab05/README.md) |
| 7 | Kubernetes | [07-kubernetes](07-kubernetes/README.md) | [TP07](../TP/lab07/README.md), [TP08](../TP/lab08/README.md), [TP09](../TP/lab09/README.md) |

> Les chapitres 4 et 5 n'ont pas encore été fournis. Les numéros de TP entre parenthèses sont une hypothèse à confirmer.

## Fil conducteur

```text
Ch. 1  Fondations        →  pourquoi le cloud natif ?
Ch. 2-6  OpenStack (IaaS) →  Keystone · Nova · Glance · Cinder/Swift · Neutron · IaC
Ch. 7  Kubernetes (k3s)  →  orchestration des conteneurs sur l'infrastructure OpenStack
```

## Notions clés

- **IaaS / OpenStack** : Keystone, Nova, Glance, Cinder, Swift, Neutron
- **Infrastructure as Code** : OpenTofu, state, drift
- **Orchestration** : Kubernetes (k3s), Deployments, Services
- **Conteneurs et livraison** : Docker, registre privé, rolling update, rollback
- **Observabilité** : événements, journaux, métriques

## Révisions

- [Révision TP01](../TP/lab01/REVISION.md)
- [Révision TP02 (avec corrigé)](../TP/lab02/REVISION.md)
