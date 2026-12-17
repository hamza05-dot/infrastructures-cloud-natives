# TP07 — Un cluster Kubernetes (k3s) sur OpenStack

> **Cours :** Infrastructures Cloud Natives · **Auteur :** Hamza

**Outils / services :** Nova, Neutron, k3s, `kubectl`, OpenTofu

---

## Objectifs

- Construire l'infrastructure d'un cluster (réseau, routeur, groupe de sécurité, VM serveur + agent)
- Installer k3s et joindre l'agent au cluster
- Vérifier le cluster avec `kubectl get nodes`
- Relier nœuds/pods Kubernetes et instances/ports OpenStack
- Automatiser le même cluster avec OpenTofu

## Déroulement

1. Préparer l'image, la clé et `kubectl`
2. Construire l'infrastructure (couche OpenStack)
3. Installer k3s (couche Kubernetes)
4. Vérifier le cluster
5. Le cluster vu d'OpenStack
6. Nettoyage
7. Automatisation avec OpenTofu

## Contenu du dossier

| Élément | Description |
|---|---|
| `README.md` | Énoncé du TP |
| `tofu/` | Projet OpenTofu (réseau, sécurité, calcul, cloud-init, variables) |
| `images/` | Topologie |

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
