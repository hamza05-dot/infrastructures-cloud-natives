# TP09 — Du code au déploiement : conteneurs, registre et déploiement continu

> **Cours :** Infrastructures Cloud Natives · **Auteur :** Hamza

**Outils / services :** Docker, registre privé, k3s, Cinder, OpenTofu

---

## Objectifs

- Ajouter une `build-vm` hors cluster qui construit et stocke les images
- Héberger un registre d'images privé (volume Cinder + groupe de sécurité)
- Construire, publier et déployer une image sur k3s
- Mettre à jour sans coupure (rolling update)
- Diagnostiquer une version défectueuse et revenir en arrière (rollback)

## Déroulement

1. Recréer le cluster
2. Préparer l'infrastructure du registre
3. Un registre d'images privé
4. Construire et publier la version 1
5. Faire télécharger l'image par k3s
6. Mise à jour sans coupure
7. Version défectueuse : diagnostic et retour arrière
8. Synthèse
9. Nettoyage

## Contenu du dossier

| Élément | Description |
|---|---|
| `README.md` | Énoncé du TP |
| `app/` | Application Python + Dockerfile |
| `k8s/lab09-app.yaml` | Manifest de déploiement |
| `images/` | Schéma d'architecture |

## Cours associé

- [Chapitre 7 — Kubernetes](../../Cours/07-kubernetes/README.md)

## Avant de commencer

Sur l'instance EC2, dans cet ordre (voir [`common/`](../common/README.md)) :

1. `~/restore_after_reboot.sh` — seulement si l'instance a été redémarrée ;
2. `~/purge_all.sh --yes` — à chaque début de TP.

## Compte rendu

- [ ] Compte rendu rédigé → `../../Compte_rendu/` *(à ajouter)*
- [ ] Captures d'écran des résultats clés
- [ ] Réponses aux questions de l'énoncé
- [ ] Nettoyage des ressources effectué

## Statut

| Étape | État |
|---|---|
| TP réalisé | ☐ |
| Compte rendu remis | ☐ |
