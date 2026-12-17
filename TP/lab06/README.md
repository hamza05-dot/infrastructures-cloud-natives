# TP06 — Infrastructure as Code : provisionner OpenStack avec OpenTofu

> **Cours :** Infrastructures Cloud Natives · **Auteur :** Hamza

**Outils / services :** OpenTofu (HCL), provider OpenStack, `clouds.yaml`

---

## Objectifs

- Configurer OpenTofu pour dialoguer avec OpenStack
- Traduire l'architecture bastion du Lab 05 en HCL
- Utiliser les data sources, comprendre le state et les dépendances
- Observer et corriger une dérive de configuration (drift)

## Déroulement

1. Installer OpenTofu et préparer l'authentification
2. Provider, variables et data sources
3. Déployer le socle public
4. Compléter l'architecture privée
5. Observer et corriger le drift
6. Destruction de l'infrastructure

## Contenu du dossier

| Élément | Description |
|---|---|
| `README.md` | Énoncé du TP |
| `opentofu-reference.md` | Référence OpenTofu |
| `images/` | Topologie |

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
