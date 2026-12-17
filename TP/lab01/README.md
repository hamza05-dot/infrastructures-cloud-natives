# TP01 — Déploiement et exploration d'une infrastructure OpenStack

> **Cours :** Infrastructures Cloud Natives · **Auteur :** Hamza

**Outils / services :** DevStack, Horizon, CLI `openstack`, AWS EC2

---

## Objectifs

- Provisionner l'instance EC2 et installer DevStack
- Vérifier les services OpenStack (compute, réseau, stockage, images)
- Créer une VM via Horizon puis via la CLI
- Accéder à la VM (IP flottante, SSH) et comprendre le routage réseau
- Nettoyer les ressources

## Déroulement

1. Provisionnement de l'instance EC2 (+ vérification de la virtualisation imbriquée)
2. Installation de DevStack
3. Vérification des services
4. Création d'une VM avec Horizon (réseau, routeur, sécurité, IP flottante)
5. Connexion SSH depuis l'hôte EC2
6. Création d'une VM avec la CLI
7. Nettoyage

## Contenu du dossier

| Élément | Description |
|---|---|
| `README.md` | Énoncé du TP |
| [`REVISION.md`](REVISION.md) | Questions de révision (knowledge check) |
| `install-guide.md` | Guide d'installation illustré (console AWS) |
| `img/` | Captures d'écran |

## Cours associé

- [Chapitre 2 — Infrastructure IaaS et provisionnement avec OpenStack](../../Cours/02-iaas-openstack/README.md)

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
