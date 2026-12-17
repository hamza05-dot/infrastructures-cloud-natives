# TP03 — Compute & Images : Nova et Glance

> **Cours :** Infrastructures Cloud Natives · **Auteur :** Hamza

**Outils / services :** Nova, Glance, cloud-init, libvirt / KVM

---

## Objectifs

- Comprendre l'architecture de Nova
- Gérer les images Glance (import, formats, visibilité, partage)
- Définir des gabarits (flavors)
- Personnaliser une instance avec cloud-init
- Piloter le cycle de vie d'une instance (stop, pause, suspend, shelve, resize)
- Créer un snapshot et redéployer

## Déroulement

1. Architecture de Nova
2. Glance : gestion des images
3. Les gabarits (flavors)
4. Personnalisation au démarrage avec cloud-init
5. Cycle de vie d'une instance
6. Snapshots d'instance
7. Nettoyage

## Contenu du dossier

| Élément | Description |
|---|---|
| `README.md` | Énoncé du TP |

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
