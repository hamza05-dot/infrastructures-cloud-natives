# TP04 — Services de stockage : Cinder et Swift

> **Cours :** Infrastructures Cloud Natives · **Auteur :** Hamza

**Outils / services :** Cinder, Swift, cinder-backup, nginx, cloud-init

---

## Objectifs

- Distinguer stockage bloc (Cinder) et stockage objet (Swift)
- Publier un site web dans un conteneur Swift public
- Créer une instance web avec un volume Cinder persistant
- Prouver la persistance après suppression de l'instance
- Protéger les données : snapshot et sauvegarde

## Déroulement

1. Préparer l'environnement (Swift + cinder-backup, réinstallation DevStack)
2. Concepts : stockage bloc et objet
3. Publier les fichiers du site dans Swift
4. Créer l'instance web et son volume
5. Préparer le volume dans l'instance
6. Déployer le site depuis Swift
7. Prouver la persistance
8. Protéger les données : snapshot et sauvegarde
9. Nettoyage

## Contenu du dossier

| Élément | Description |
|---|---|
| `README.md` | Énoncé du TP |
| `images/` | Schémas du TP |

## Avant de commencer

Sur l'instance EC2, dans cet ordre (voir [`common/`](../common/README.md)) :

1. `~/restore_after_reboot.sh` — seulement si l'instance a été redémarrée ;
2. `~/purge_all.sh --yes` — à chaque début de TP.

## Compte rendu

- [x] Compte rendu rédigé → [`Compte_rendu/lab04`](../../Compte_rendu/lab04/README.md)
- [x] Captures d'écran des résultats clés (dans le fichier original)
- [ ] Réponses aux questions de l'énoncé
- [ ] Nettoyage des ressources effectué

## Statut

| Étape | État |
|---|---|
| TP réalisé | ☑ |
| Compte rendu remis | ☑ |
