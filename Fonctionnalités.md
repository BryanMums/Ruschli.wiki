# Must have
Les fonctionnalités importantes du projet.
## Concernant l’interface de l’administrateur
### Gestion des utilisateurs
Permettre à l’administrateur d’ajouter le personnel. Différentes informations devront être présentes comme le nom, prénom, adresse, numéro de téléphone, date de naissance, email ou encore rôle dans le home. (D’autres informations plutôt facultatif pourraient encore être ajoutées pendant le déroulement du projet)

Permettre de créer des groupes de personnes et d’y assigner une ou plusieurs personnes. Ces groupes de personnes représentent les différents secteurs dans le home, c’est-à-dire : Direction, Soins, Cuisine, Nettoyage, Animation. 
Permettre de gérer quelques droits concernant la visualisation d’informations pouvant être sensibles. L’administrateur pourra également désactiver des comptes.
### Gestion des résidents
Permettre à l’administrateur d’ajouter des résidents. Les informations importantes seront : Nom, prénom, date d’anniversaire, etc. Ajout des allergies ainsi que des médicaments. Ajout de personnes à contacter en cas de problèmes.

Permettre de lier des salles (chambres) à une personne. 
### Gestion des salles
Ajouts des salles (chambres ou salle commune). Ces salles seront utiles concernant les messages. Si on a besoin d’une personne ou qu’il y a une réunion de prévu, on pourra spécifier facilement l’endroit.
### Définir des messages préparés
L’administrateur peut définir des messages préparés pour accélérer l’envoi de messages entre utilisateurs. Ces messages se composent ainsi :
* Un titre clair.
* Une description pour donner plus d’informations si nécessaires.
* Possibilité de choisir un ou plusieurs résidents.
* Possibilité de choisir une ou plusieurs salles.
* Possibilité de choisir une date et une heure.
* Choix à qui le message sera envoyé :
   * Une ou plusieurs personnes
   * Un ou plusieurs groupes

Des exemples de messages seraient : 
* Nettoyage d’une salle. L’utilisateur devra seulement spécifier la salle à nettoyer et à qui envoyer. (Par défaut groupe “Nettoyage”)
* Absence à midi d’un résident pour manger. L’utilisateur devra spécifier le résident et la date. 

Le but est d’optimiser le temps des utilisateurs et de leur permettre de communiquer rapidement. 
## Concernant l’application du personnel
### Connexion / Déconnexion
Permettre à l’utilisateur de se connecter et se déconnecter de l’application. Le mot de passe pourra être changé par l’utilisateur et peut-être réinitialisé par l’administrateur. La personne doit se connecter au début de chaque journée et se déconnecter quand elle a fini (Ou déconnexion automatique à la fin de la journée)
### Envoi de messages
L’utilisateur pourra envoyer des messages envers d’autres utilisateurs ou directement à des groupes. Il aura la possibilité de sélectionner des messages préparés ou d’en créer un en entier. Après l’envoi d’un message, il ne pourra pas le modifier ou le supprimer. 
### Réception de messages
Quand l’utilisateur recevra le message, il recevra une notification et aura la possibilité de l’archiver dans son calendrier et/ou dans celui de son secteur. Certains messages s’archivent directement selon certains critères (défini par l’administrateur ou la personne envoyant le message).
### Gestion des calendriers
Quand on parle de calendrier, on ne parle pas de calendrier comme sur Outlook mais plutôt d’une page regroupant les messages archivés selon les jours. 
Les utilisateurs pourront gérer leur calendrier. Ajouter, modifier ou supprimer ce qu’ils veulent dans leur calendrier personnel. Ils pourront faire de même dans celui du secteur, qui est lui partagé, selon les droits donnés par l’administrateur.
### Visualisation des résidents
Les utilisateurs pourront consulter la liste des résidents depuis l’application et obtenir les informations importantes les concernants. Les informations dites “sensibles” ne pourront être vu que par les personnes ayant les droits. 
### Notifications
Les personnes recevant un message, auront une notification de leur application pour être prévenu le plus rapidement possible. Ces notifications apparaîtront que pendant les heures où la personne est connectée. 

# Nice to have
Les fonctionnalités qui ne sont pas indispensables et pouvant être intégrées s’il reste du temps.
### Récupérations d’informations
Le hôme a déjà une solution informatisée concernant les employés et les résidents. Leurs informations sont stockés mais malheureusement pas chez eux. Ce qui serait intéressant de réaliser, cela serait de récupérer ces informations pour les avoirs dans l’interface de l’administration. 

Ces informations sont accessibles via une interface web par l’administrateur.
La fonctionnalité serait de soit récupérer ces informations directement, via une requête ou une API, ou alors d’exporter ces informations dans un fichier et les importer dans notre interface web.
### Envoi de message et ajout dans le calendrier
L’administrateur pourrait envoyer des messages, enregistrer des rendez-vous directement dans les calendriers depuis son interface web.
### Gestion des notifications
Pour le moment, les notifications se font si l’utilisateur est connecté. Le but serait d’enlever le fait que l’utilisateur doit se connecter le matin mais de le notifier que pendant ses heures de travail selon les horaires.
### Gestion des menus
Permettre à l’administrateur d’entrer les différents menus de la semaine ainsi que les différents choix. Permettre aux utilisateurs de voir les différents menus et de les sélectionner pour chacun des résidents. Création d’une page résumée pour la cuisine.
### Système d’alertes
Permettre aux utilisateurs de créer une alerte si une personne est manquante ou si elle est sortie du home sans autorisations.