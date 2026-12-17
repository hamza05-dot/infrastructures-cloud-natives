# TP08 — Kubernetes sur OpenStack : déployer, faire évoluer et observer une application

> **Cours :** Infrastructures Cloud Natives · **Auteur :** Hamza

**Outils / services :** k3s, `kubectl`, OpenTofu, application Guestbook (frontend + Redis)

---

## Objectifs

- Recréer le cluster en une commande avec OpenTofu
- Déployer une application de trois microservices
- Observer état désiré, découverte de services, auto-réparation, mise à l'échelle
- Utiliser événements, journaux et métriques
- Identifier la couche responsable (Kubernetes ou OpenStack)

## Déroulement

1. Recréer le cluster (couche Infrastructure)
2. État désiré : déployer l'application
3. Découverte de services
4. Auto-réparation (sans état / avec état)
5. Mise à l'échelle : plateforme et infrastructure
6. Synthèse
7. Nettoyage

## Contenu du dossier

| Élément | Description |
|---|---|
| `README.md` | Énoncé du TP |
| `k8s/guestbook.yaml` | Manifest Kubernetes de l'application |
| `images/` | Schéma de l'application |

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
