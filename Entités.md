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
| Descritpion | Text | Description de la tâche |
| Resident | ManyToMany(resident) | Les résidents liés à la tâche |
| Room | ManyToMany(room) | Les salles liées à la tâche |
| Receiver | ManyToMany(user) | A qui la tâche est destinée |
| CopyReceiver | ManyToMany(user)  | Qui a le droit de voir la tâche mais ne peut rien faire dessus |
| Sender | Integer | Utilisateur qui a créé la tâche |
| Create_date | Date | Date de création de la tâche |
| Update_date | Date | Date d'édition de la tâche |
| NeedTaker | Integer | 0 ou 1 : Besoin d'une personne qui s'en occupe |

### Relations

## TaskeDate


### Caractéristiques

### Relations

## TaskType

### Caractéristiques

### Relations

## Comment

### Caractéristiques

### Relations

