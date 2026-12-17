# Lab 03 — Compute & Images : Nova et Glance

**Compte rendu** — Hamza Arfaoui, ING-4 CIM-J (classe C)

## Partie 0 — Vérification de l'environnement OpenStack

![Partie 0 — Vérification de l'environnement OpenStack (1)](images/lab03-01.png)

![Partie 0 — Vérification de l'environnement OpenStack (2)](images/lab03-02.png)

![Partie 0 — Vérification de l'environnement OpenStack (3)](images/lab03-03.png)

![Partie 0 — Vérification de l'environnement OpenStack (4)](images/lab03-04.png)

![Partie 0 — Vérification de l'environnement OpenStack (5)](images/lab03-05.png)

**Q1. Quels services Nova apparaissent dans `openstack compute service list` ? Expliquez en une phrase le rôle de chacun (`nova-scheduler`, `nova-conductor`, `nova-compute`).**

**R1 :** On voit `nova-scheduler`, `nova-conductor` (x2) et `nova-compute`. Le scheduler choisit l’hôte de calcul où placer l’instance. Le conductor sert d’intermédiaire avec la base de données et orchestre les opérations longues. Le compute pilote l’hyperviseur (libvirt/KVM) pour créer et gérer les VM.

## Partie 1 — Glance : gestion des images

### 1.1 Explorer les images existantes

![1.1 Explorer les images existantes (1)](images/lab03-06.png)

**Q2. Relevez le format disque (`disk_format`), le format conteneur (`container_format`), la taille, la visibilité et le propriétaire de l'image CirrOS.**

**R2 :** CirrOS est en `qcow2`, conteneur `bare`, d’environ 21 Mo, visibilité `public`, et appartient à un projet 98dc0e6651ea49108014a6fa018b2879

### 1.2 Importer une image Ubuntu cloud

![1.2 Importer une image Ubuntu cloud (1)](images/lab03-07.png)

**Q3. Quel est le format réel du fichier selon `qemu-img info` ? Comparez sa taille sur disque (disk size) et sa taille virtuelle (virtual size). Pourquoi ces deux valeurs diffèrent-elles ?**

**R3 :** le format réel est `qcow2`. La taille sur disque est petite (environ 250 Mo) et la taille virtuelle plus grande (environ 3,5 Go). Le qcow2 est compressé et ne stocke que les blocs utilisés, alors que la taille virtuelle est celle du disque vu par la VM.

![1.2 Importer une image Ubuntu cloud (2)](images/lab03-08.png)

![1.2 Importer une image Ubuntu cloud (3)](images/lab03-09.png)

**Q4. Quel est le nom du fichier stocké par Glance ? Quel lien a-t-il avec l'image ? À quoi servent `--min-disk` et `--min-ram` ?**

**R4 :** Le fichier porte comme nom l’UUID de l’image (`/opt/stack/data/glance/images/2ce21678-d92b-4276-9169-188b164f9718`). `--min-disk` est la taille minimale de disque (4 Go) et `--min-ram` la RAM minimale (512 Mo) que doit avoir un gabarit pour lancer l’image.

### 1.3 Visibilité et partage entre projets

#### a) Créer un projet et un utilisateur de test
![a) Créer un projet et un utilisateur de test (1)](images/lab03-10.png)

![a) Créer un projet et un utilisateur de test (2)](images/lab03-11.png)

#### b) Vérifier que l'image est invisible pour le nouveau projet
![b) Vérifier que l'image est invisible pour le nouveau projet (1)](images/lab03-12.png)

#### c) Partager l'image avec le projet
![c) Partager l'image avec le projet (1)](images/lab03-13.png)

#### d) Accepter le partage
![d) Accepter le partage (1)](images/lab03-14.png)

![d) Accepter le partage (2)](images/lab03-15.png)

**Q5. L'image est-elle visible pour `student-lab03` avant le partage ? Après le partage mais avant l'acceptation ? Après l'acceptation ? Quel est le statut du membre (`pending`, `accepted`, `rejected`) à chaque étape ?**

**R5 :** Avant le partage, l’image est invisible et il n’y a aucun membre. Après le partage et avant l’acceptation, elle n’apparaît pas dans `image list` et le statut est `pending`. Après l’acceptation, elle est visible et le statut est `accepted`.

**Q6. Quelle différence entre une image `shared` et une image `community` ? Qui peut rendre une image `public` et pourquoi cette opération est-elle réservée à ce rôle ?**

**R6 :** Une image `shared` n’est visible que par les projets avec lesquels on la partage, et chacun doit accepter. Une image `community` est accessible à tous par son ID, sans acceptation, mais n’apparaît pas dans la liste par défaut. Seul l’administrateur peut rendre une image `public`, car elle devient visible par tous les projets du cloud (sécurité, licences, stockage)

## Partie 2 — Les gabarits (flavors)

![Partie 2 — Les gabarits (flavors) (1)](images/lab03-16.png)

![Partie 2 — Les gabarits (flavors) (2)](images/lab03-17.png)

![Partie 2 — Les gabarits (flavors) (3)](images/lab03-18.png)

![Partie 2 — Les gabarits (flavors) (4)](images/lab03-19.png)

**Q7. Peut-on lancer l'image Ubuntu avec le gabarit `m1.tiny` ? Testez puis expliquez le message obtenu en lien avec `--min-disk` et `--min-ram`.**

![Partie 2 — Les gabarits (flavors) (5)](images/lab03-20.png)

**R7 :** Non. `m1.tiny` a 1 Go de disque, alors que l’image demande `min_disk` = 4 Go, donc Nova refuse avec « Flavor’s disk is too small for requested image ». La RAM de 512 Mo respecte `min_ram`.

**Q8. Le gabarit `lab03.private` apparaît-il dans `openstack flavor list` lorsqu'on est connecté avec un autre projet ? À quoi sert un gabarit privé dans un cloud d'entreprise ?**

**R8 :** Non, il n’apparaît que pour `project-lab03` (et l’admin). Un gabarit privé sert à réserver des configurations spéciales à un client ou un département (gros gabarit, GPU, tarification), pour contrôler l’accès et les coûts.

## Partie 3 — Personnalisation au démarrage avec cloud-init

### 3.1 Préparer le réseau et l'accès à l'instance

#### a) Réseau privé, sous-réseau et routeur
![a) Réseau privé, sous-réseau et routeur (1)](images/lab03-21.png)

![a) Réseau privé, sous-réseau et routeur (2)](images/lab03-22.png)

![a) Réseau privé, sous-réseau et routeur (3)](images/lab03-23.png)

![a) Réseau privé, sous-réseau et routeur (4)](images/lab03-24.png)

#### b) Groupe de sécurité
![b) Groupe de sécurité (1)](images/lab03-25.png)

![b) Groupe de sécurité (2)](images/lab03-26.png)

![b) Groupe de sécurité (3)](images/lab03-27.png)

![b) Groupe de sécurité (4)](images/lab03-28.png)

![b) Groupe de sécurité (5)](images/lab03-29.png)

#### c) Paire de clés
![c) Paire de clés (1)](images/lab03-30.png)

### 3.2 Écrire le fichier user-data

![3.2 Écrire le fichier user-data (1)](images/lab03-31.png)

### 3.3 Lancer l'instance

#### a) Créer l'instance
![a) Créer l'instance (1)](images/lab03-32.png)

#### b) Associer une IP flottante
![b) Associer une IP flottante (1)](images/lab03-33.png)

#### c) Suivre le démarrage
![c) Suivre le démarrage (1)](images/lab03-34.png)

#### d) Tester le service web
![d) Tester le service web (1)](images/lab03-35.png)

## Partie 4 — Cycle de vie d'une instance

![Partie 4 — Cycle de vie d'une instance (1)](images/lab03-36.png)

#### a) Arrêt et redémarrage
![a) Arrêt et redémarrage (1)](images/lab03-37.png)

#### b) Pause
![b) Pause (1)](images/lab03-38.png)

#### c) Suspension
![c) Suspension (1)](images/lab03-39.png)

#### d) Mise en réserve (shelve)
![d) Mise en réserve (shelve) (1)](images/lab03-40.png)

![d) Mise en réserve (shelve) (2)](images/lab03-41.png)

#### e) Redémarrages
![e) Redémarrages (1)](images/lab03-42.png)

![e) Redémarrages (2)](images/lab03-43.png)

**Q9. Complétez le tableau suivant :**

| Opération | Statut Nova | État libvirt | Où se trouve l'état mémoire ? | Ressources (CPU/RAM) libérées sur l'hôte ? | Serveur web actif après l'opération inverse ? |
|---|---|---|---|---|---|
| stop | SHUTOFF | shut off | Perdu (seul le disque est conservé) | Non, l'allocation reste réservée | Non, il faut relance_web |
| pause | PAUSED | paused | Dans la RAM de l'hôte | Non | Oui |
| suspend | SUSPENDED | shut off (état sauvegardé) | Sauvegardé sur le disque de l'hôte | Partiellement : le processus qemu est arrêté mais l'allocation Nova reste | Oui |
| shelve | SHELVED_OFFLOADED | Aucune VM | Perdu (le disque est dans une image Glance) | Oui | Non, il faut relance_web |

**R9 :** voir le tableau ci-dessus.

**Q10. Après `shelve`, une nouvelle image apparaît dans Glance. Pourquoi ? Que se passe-t-il au moment du `unshelve` ?**

**R10 :** `shelve` crée un snapshot de l’instance dans Glance pour garder son disque, car la VM est retirée de l’hôte. Au `unshelve`, Nova recrée la VM sur un hôte à partir de cette image et la redémarre. Le snapshot est ensuite supprimé.

**Q11. Différence entre `reboot --soft` et `reboot --hard` ?**

**R11 :** `reboot --soft` demande à l’OS invité de redémarrer proprement. `reboot --hard` coupe puis relance la VM brutalement, comme un débranchement, et sert quand la VM est bloquée.

### 4.1 Redimensionnement (resize)

![4.1 Redimensionnement (resize) (1)](images/lab03-44.png)

![4.1 Redimensionnement (resize) (2)](images/lab03-45.png)

![4.1 Redimensionnement (resize) (3)](images/lab03-46.png)

![4.1 Redimensionnement (resize) (4)](images/lab03-47.png)

**Q12. Quel est le statut de l'instance juste après le resize, avant confirmation ? Que permettent `openstack server resize revert` et `openstack server resize confirm` ?**

**R12 :** Le statut est `VERIFY_RESIZE`. `resize revert` annule et revient à l’ancien gabarit, et `resize confirm` valide le nouveau gabarit et supprime l’ancienne version.

**Q13. Que se passe-t-il lors du redimensionnement vers `m1.tiny` et pourquoi ? Comparez la taille minimale indiquée dans le message d'erreur avec le `min_disk` de l'image Ubuntu : pourquoi ces deux valeurs diffèrent-elles ?**

**R13 :** Le resize vers `m1.tiny` échoue, car son disque (1 Go) est plus petit que le disque actuel (8 Go) et on ne peut pas réduire un disque. Le message donne la taille réelle de l’image (virtuelle, environ 3,5 Go), alors que `min_disk` (4 Go) est une valeur fixée à la création, avec une marge. Les deux valeurs diffèrent donc.

### 4.2 Historique des actions

![4.2 Historique des actions (1)](images/lab03-48.png)

![4.2 Historique des actions (2)](images/lab03-49.png)

**Q14. À quoi sert le `request-id` ? En quoi cet historique est-il utile en exploitation ?**

**R14 :** Le `request-id` est l’identifiant unique d’une requête API. Il permet de retrouver l’action dans les logs de tous les services. L’historique sert à l’audit et au dépannage : qui a fait quoi, quand, et si l’action a réussi.

![4.2 Historique des actions (3)](images/lab03-50.png)

## Partie 5 — Snapshots d'instance

![Partie 5 — Snapshots d'instance (1)](images/lab03-51.png)

![Partie 5 — Snapshots d'instance (2)](images/lab03-52.png)

![Partie 5 — Snapshots d'instance (3)](images/lab03-53.png)

![Partie 5 — Snapshots d'instance (4)](images/lab03-54.png)

![Partie 5 — Snapshots d'instance (5)](images/lab03-55.png)

![Partie 5 — Snapshots d'instance (6)](images/lab03-56.png)

**Q15. Le clone contient-il la modification faite à la main ? Le serveur web est-il démarré automatiquement ? Expliquez.**

**R15 :** Oui, le clone contient la modification, car le snapshot copie le disque. Le serveur web ne démarre pas tout seul : le user-data (cloud-init) n’a pas été donné au clone, et le processus Python lancé à la main n’est pas dans le snapshot (il n’est pas sauvegardé avec le disque). Il faut le relancer.

## Partie 6 — Côté hyperviseur : ce que Nova a créé

### 6.1 La machine virtuelle dans libvirt

![6.1 La machine virtuelle dans libvirt (1)](images/lab03-57.png)

![6.1 La machine virtuelle dans libvirt (2)](images/lab03-58.png)

### 6.2 Le disque de l'instance

![6.2 Le disque de l'instance (1)](images/lab03-59.png)

![6.2 Le disque de l'instance (2)](images/lab03-60.png)

### 6.3 Comparaison avec le clone

![6.3 Comparaison avec le clone (1)](images/lab03-61.png)

**Q16. Retrouvez dans le XML libvirt le nombre de vCPU et la quantité de mémoire. Correspondent-ils au gabarit actuel de l'instance ?**

**R16 :** Dans le XML on trouve `<vcpu>2</vcpu>` et `<memory unit='KiB'>2097152</memory>` (2 Go). Cela correspond au gabarit `lab03.medium`, si le resize a été confirmé.

## Nettoyage

#### a) Supprimer le clone, son IP flottante et le snapshot
![a) Supprimer le clone, son IP flottante et le snapshot (1)](images/lab03-62.png)

#### b) Mettre vm-web de côté
![b) Mettre vm-web de côté (1)](images/lab03-63.png)

#### c) Vérifier qu'il ne reste pas de ressources orphelines
![c) Vérifier qu'il ne reste pas de ressources orphelines (1)](images/lab03-64.png)

![c) Vérifier qu'il ne reste pas de ressources orphelines (2)](images/lab03-65.png)

#### d) Ressources conservées pour le Lab 04
![d) Ressources conservées pour le Lab 04 (1)](images/lab03-66.png)

![d) Ressources conservées pour le Lab 04 (2)](images/lab03-67.png)

![d) Ressources conservées pour le Lab 04 (3)](images/lab03-68.png)
