# TP05 — Neutron : isoler des instances privées derrière un bastion

> **Cours :** Infrastructures Cloud Natives · **Auteur :** Hamza

**Outils / services :** Neutron, groupes de sécurité, SSH par rebond

---

## Objectifs

- Créer des réseaux self-service avec un plan d'adressage maîtrisé
- Relier les réseaux via un routeur connecté à `public`
- Appliquer le moindre privilège avec les groupes de sécurité
- Administrer une instance privée par rebond SSH via un bastion

## Déroulement

1. Explorer les réseaux existants
2. Créer le réseau exposé
3. Accès externe via un routeur
4. Réseau privé relié au routeur
5. Lancer les instances
6. Groupes de sécurité (création, attachement, matrice d'accès)
7. Nettoyage

## Contenu du dossier

| Élément | Description |
|---|---|
| `README.md` | Énoncé du TP |
| `images/` | Topologie et schémas |

## Cours associé

- [Chapitre 6 — OpenStack Neutron : architecture, SDN et gestion du réseau cloud](../../Cours/06-neutron/README.md)

## Avant de commencer

Sur l'instance EC2, dans cet ordre (voir [`common/`](../common/README.md)) :

1. `~/restore_after_reboot.sh` — seulement si l'instance a été redémarrée ;
2. `~/purge_all.sh --yes` — à chaque début de TP.

## Compte rendu

- [x] Compte rendu rédigé → [`Compte_rendu/lab05`](../../Compte_rendu/lab05/README.md)
- [ ] Captures d'écran des résultats clés
- [ ] Réponses aux questions de l'énoncé
- [ ] Nettoyage des ressources effectué

## Statut

| Étape | État |
|---|---|
| TP réalisé | ☑ |
| Compte rendu remis | ◐ (en cours) |
