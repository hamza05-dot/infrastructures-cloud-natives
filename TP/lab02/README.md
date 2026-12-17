# TP02 — Keystone : identité, projets et contrôle d'accès

> **Cours :** Infrastructures Cloud Natives · **Auteur :** Hamza

**Outils / services :** Keystone, CLI `openstack`, `curl`, `clouds.yaml`

---

## Objectifs

- Comprendre jeton, catalogue de services et endpoints
- Interroger les API REST directement (`curl`, mode `--debug`)
- Créer projets, utilisateurs, groupes et rôles
- Vérifier l'isolation entre projets et le RBAC (`admin`, `member`, `reader`)
- Lire les politiques d'accès d'un service

## Déroulement

1. De la CLI aux API REST d'OpenStack
2. Projets, utilisateurs et rôles
3. Isolation et contrôle d'accès
4. Nettoyage

## Contenu du dossier

| Élément | Description |
|---|---|
| `README.md` | Énoncé du TP |
| [`REVISION.md`](REVISION.md) | Questions de révision (knowledge check) avec corrigé |

## Cours associé

- [Chapitre 3 — Keystone : identité et contrôle d'accès](../../Cours/03-keystone/README.md)

## Avant de commencer

Sur l'instance EC2, dans cet ordre (voir [`common/`](../common/README.md)) :

1. `~/restore_after_reboot.sh` — seulement si l'instance a été redémarrée ;
2. `~/purge_all.sh --yes` — à chaque début de TP.

## Compte rendu

- [x] Compte rendu rédigé → [`Compte_rendu/lab02`](../../Compte_rendu/lab02/README.md)
- [x] Captures d'écran des résultats clés (dans le fichier original)
- [ ] Réponses aux questions de l'énoncé
- [ ] Nettoyage des ressources effectué

## Statut

| Étape | État |
|---|---|
| TP réalisé | ☑ |
| Compte rendu remis | ☑ |
