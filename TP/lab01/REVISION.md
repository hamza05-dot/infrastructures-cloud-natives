# Révision — TP01 : Déploiement et exploration d'une infrastructure OpenStack

> Knowledge check du TP01 (`Revision-lab01.html`). Les réponses ne sont pas fournies dans le fichier d'origine.

## Partie A – QCM (une seule bonne réponse)

**1.** Pourquoi faut-il activer la virtualisation imbriquée sur l'instance EC2 ?

- a) Pour que Horizon soit accessible sur le port 80
- b) Pour que KVM puisse utiliser les extensions matérielles du CPU dans une machine déjà virtuelle
- c) Pour permettre à DevStack de télécharger ses paquets
- d) Pour attribuer une IP élastique à l'instance

**2.** Que fait la commande `source openrc admin admin` ?

- a) Elle installe le client OpenStack
- b) Elle démarre les services OpenStack
- c) Elle charge dans le shell les variables d'authentification auprès de Keystone
- d) Elle crée l'utilisateur `admin`

**3.** Quel service OpenStack fournit l'image `cirros` utilisée pour créer la VM ?

- a) Nova
- b) Glance
- c) Cinder
- d) Keystone

**4.** Que représente le flavor `m1.tiny` ?

- a) Une image de système d'exploitation
- b) Un gabarit de ressources (vCPU, RAM, disque) pour la VM
- c) Un groupe de sécurité
- d) Un type de réseau

**5.** Une VM vient d'être créée sur `horizon-network`. Sans IP flottante, depuis où est-elle joignable ?

- a) Depuis Internet
- b) Depuis le poste de l'étudiant
- c) Uniquement depuis le réseau privé `horizon-network`
- d) Depuis n'importe quel réseau OpenStack

**6.** Quel composant traduit l'IP flottante en IP fixe de la VM ?

- a) Le groupe de sécurité
- b) Le sous-réseau
- c) Le routeur
- d) Keystone

**7.** Dans la VM, la commande `ip a` affiche :

- a) Uniquement l'IP flottante
- b) Uniquement l'IP fixe
- c) L'IP fixe et l'IP flottante
- d) Aucune adresse IP

## Partie B – Questions courtes

**8.** Pourquoi ne peut-on pas se connecter en SSH à la VM directement depuis son poste, avec l'IP flottante ?

**9.** Citez les éléments nécessaires pour qu'une VM soit accessible en SSH.

**10.** Quelle est la différence entre une IP fixe et une IP flottante ?

**11.** Horizon et la CLI `openstack` donnent-ils accès aux mêmes fonctionnalités ? Pourquoi ?

## Partie C – Dépannage

**12.** Un étudiant lance `ssh -i cli-keypair.pem cirros@172.24.4.15` depuis l'EC2. La commande reste bloquée puis affiche `Connection timed out`. Proposez deux causes possibles et les commandes pour les vérifier.

**13.** La commande SSH affiche `Permission denied (publickey)`. Que faut-il vérifier ?

**14.** Lors de l'association d'une IP flottante, OpenStack renvoie : `External network ... is not reachable from subnet ...`. Que manque-t-il ?

In [ ]:
