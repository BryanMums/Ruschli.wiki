Les différentes entités du projet, à modifier ou à confirmer après la réunion avec le client.
## User
Un utilisateur qui pourra se connecter à l'application mobile. L'utilisateur est un employé du hôme. 
### Caractéristiques
| Champ        | Type           | Description  |
| ------------- |-------------| -----|
| Id | Integer  | ID de l'utilisateur |
| Firstname | Varchar(20)  | Prénom de l'employé |
| Lastname | Varchar(20)  | Nom de l'employé |
| Email | Varchar(50)  | Adresse email de l'employé |
| Password | Varchar(50)  | Mot de passe de l'utilisateur |
| Birthdate | Date  | Date d'anniversaire de l'employé |

### Relations
Il y a une relation entre **User** et **Group** : Un utilisateur peut avoir plusieurs groupes. 

## Group
Un groupe représente un secteur d'activités concernant le home. Par exemple : Direction, Soin, Animation, etc.

### Caractéristiques
| Champ        | Type           | Description  |
| ------------- |-------------| -----|
| Id | Integer  | ID du groupe |
| Title | Varchar(20)  | Titre du groupe |
| Description | Text  | Description du groupe |

### Relations
Il y a une relation entre **Group** et **User** : Un groupe peut avoir plusieurs utilisateurs.

## Resident
Un résident est une personne (agée) recevant les services du hôme.

### Caractéristiques
| Champ        | Type           | Description  |
| ------------- |-------------| -----|
| Id | Integer  | ID du résident |
| Firstname | Varchar(20)  | Prénom du résident |
| Lastname | Varchar(20)  | Nom du résident |
| Image | Varchar(70)  | Photo du résident (A voir) |
| Birthdate | Date  | Date d'anniversaire du résident |
| Room | Integer  | Chambre du résident |
| Comment | Text  | Remarques sur le résident |
| Allergies | Text  | Allérgies du résident |
| Medications | Text  | Médicaments du résident |
| ContactName | Varchar(40)  | Nom de la personne à contacter en cas de problèmes |
| ContactPhone | Varchar(20)  | Numéro de téléphone de la personne à contacter |
| active | Boolean | Si le résident est encore d'actualité |

### Relations
Il y a une relation entre **Resident** et **Room** : Un résident à une chambre à lui.

## Room
Une salle qui appartient soit à un résident soit qui est commune. 
### Caractéristiques
| Champ        | Type           | Description  |
| ------------- |-------------| -----|
| Id | Integer  | ID de la salle |
| Title | Varchar(20)  | Titre de la salle |
| Number | Integer | Numéro de la salle |
| Floor | Integer  | Étage de la salle |

### Relations

## Task
Une tâche est une information concernant le travail que doit fournir les employés. Cette tâche peut être à titre informative ou une tâche à réaliser. Elle peut être unique dans le temps ou être périodique. C'est l'élément central du projet.
### Caractéristiques
| Champ        | Type           | Description  |
| ------------- |-------------| -----|
| Id | Integer  | ID de la tâche |
| IdTypeTask | Integer  | ID du type de tâche |
| Title | Varchar(40) | Titre de la tâche |
| Description | Text | Description de la tâche |
| Resident | ManyToMany(resident) | Les résidents liés à la tâche |
| Room | ManyToMany(room) | Les salles liées à la tâche |
| Receiver | ManyToMany(user) | A qui la tâche est destinée |
| CopyReceiver | ManyToMany(user)  | Qui a le droit de voir la tâche mais ne peut rien faire dessus |
| Sender | Integer | Utilisateur qui a créé la tâche |
| Create_date | Date | Date de création de la tâche |
| Update_date | Date | Date d'édition de la tâche |
| NeedTaker | Integer | 0 ou 1 : Besoin d'une personne qui s'en occupe |

### Relations
Une tâche a plusieurs relations :
* Avec l'entité User : ManyToMany pour Receiver et CopyReceiver. et un user possible pour sender.
* Avec l'entité Room : ManyToMany pour les rooms associés à la tâche.
* Avec l'entité Resident : ManyToMany pour les résidents associés à la tâche.
* Avec l'entité TypeTask : De quel type est la tâche

## TaskeDate
Une TaskDate représente une tâche selon une date. Elle est assez complexe car il faut gérer les cas de répétitions dans le temps. 

### Caractéristiques
| Champ        | Type           | Description  |
| ------------- |-------------| -----|
| Id | Integer  | ID de la TaskDate |
| ParentId | Integer  | ID de la TaskDate parent |
| eventType | Integer | Type de répétition de la TaskDate (0 : date unique, 1 : plage de date, 2: chaque semaine, 3 : chaque 2 semaines, 4 : chaque mois, 5 : chaque année |
| Start_date | Date | Date de départ |
| End_date | Date | Date de fin |
| Time | Time | Heure de la TaskDate |
| IdTask | Integer | La tâche liée à la TaskDate |
| active | Boolean  | Est-ce qu'elle est active ? |
| Create_date | Date | Date de création |
| Update_date | Date | Date de modification |
| isADay | Boolean | Permet de savoir s'il faut créé une "exception" |

### Relations
* Relation avec l'entité Task : Une TaskDate est liée à une seule Task

## TaskType
Une TaskType représente un modèle de tâche défini par l'administrateur. L'administrateur peut créer une tâche qui servira de modèle pour celles créées par les employés avec des valeurs par défaut et des champs pouvant ou ne pouvant pas être modifiés. Cette entitié ne sert uniquement dans le formulaire de création d'une tâche, elle permet de simplifier la vie aux employés.
### Caractéristiques
| Champ        | Type           | Description  |
| ------------- |-------------| -----|
| Id | Integer  | ID de du type |
| Name | Varchar(30) | Nom du type |
| Groups | ManyToMany(group) | groupe pouvant utiliser ce type de tâche |
| default_title | Varchar(40) | Titre par défaut |
| change_title | Boolean | Peut-il changer le titre ? |
| default_description | Text | Description par défaut |
| change_description | Boolean | Peut-il changer la description ? |
| default_resident | ManyToMany(resident) | Les résidents par défaut |
| change_resident | Boolean | Peut-il changer le/les résident(s) ? |
| default_room | ManyToMany(room) | Chambre(s) par défaut |
| change_room | Boolean | Peut-il changer la/les chambre(s) ? |
| default_receiver | ManyToMany(user) | Les receveurs par défaut |
| change_receiver | Boolean | Peut-il changer les receveurs ? |
| default_copyreceiver | ManyToMany(user) | Les copyReceiver par défaut |
| change_copyreceiver | Boolean | Peut-il changer les copyReceiver ? ? |
| default_needATaker | Boolean | Besoin d'une personne qui s'en charge défaut |
| change_description | Boolean | Peut-il changer ce besoin ? |


### Relations
Une type de tâche a plusieurs relations :
* Avec l'entité User : ManyToMany pour default_receiver et default_copyReceiver
* Avec l'entité Room : ManyToMany pour les default_room associés à la tâche.
* Avec l'entité Resident : ManyToMany pour les default_resident associés à la tâche.

## Comment
Un commentaire d'un employé concernant une tâche à une date précise donc à une Taskdate
| default_description | Text | Description par défaut |
| change_description | Boolean | Peut-il changer le titre ? |

### Caractéristiques
| Champ        | Type           | Description  |
| ------------- |-------------| -----|
| Id | Integer  | ID du commentaire |
| Author | Integer  | ID d'un user qui a écrit le commentaire |
| Date_time | Datetime | Date et heure à laquelle le commentaire a été écrit |
| Text | Text  | Contenu du commentaire |
| id_taskdate | Integer  | Le commentaire est lié à une tâche à une certaine date |

### Relations
* Lié à l'entité User : Author
* Lié à l'entié TaskDate : id_taskdate
