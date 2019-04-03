# Définir les intervenants

La classe de document `polytech` définit différent types d'intervenant sur le projet :

- les étudiants / les auteurs : ce sont les auteurs du document
- les tuteurs académiques : ce sont les enseignants qui encadrent le projet
- les tuteurs entreprise : ce sont les industriels qui encadrent le projet
- l'entreprise : c'est l'entreprise dont les industriels sont issus

## Définir les étudiants / les auteurs

Pour définir un auteur, on utilise la commande `\student` (ou de façon totalement équivalente `\author`). La commande admet trois paramètres obligatoires et un paramètre optionnel sous la forme `\student{prénom}{nom}{émail}` ou `\student[grade]{prénom}{nom}{émail}` :

- `prénom` : c'est le prénom de l'étudiant.
- `nom` : c'est le nom de l'étudiant.
- `émail` : c'est l'émail de l'étudiant. De préférence, vous devez utiliser votre émail `@etu.univ-tours.fr`.
- `grade` : c'est votre niveau d'étude actuel. 

La commande `\student` doit être répétée autant de fois qu'il y a d'auteur du document.

Pour le prénom et le nom, vous devez prendre soin d'utiliser les majuscules de façon appropriées.

Dans de nombreux cas, le grade peut être déterminé automatiquement grâce à l'utilisation de `\typereport` (cf. [Définir le type de rapport](LaTeX/Typereport)). Dans ce cas, il n'est pas nécessaire de le préciser. S'il est nécessaire de préciser le grade, `grade` devra prendre l'une des valeurs suivantes :

- `peip1`, `peip2`
- `dae3`, `dae4`, `dae5` 
- `dee3`, `dee4`, `dee5` 
- `di3`, `di4`, `di5` 
- `dii3`, `dii4`, `dii5` 
- `dms3`, `dms4`, `dms5` 

## Définir les tuteurs académiques

Pour définir un tuteur académique, on utilise la commande `\academicsupervisor`. La commande admet trois paramètres obligatoires et un paramètre optionnel sous la forme `\academicsupervisor{prénom}{nom}{émail}` ou `\academicsupervisor[affiliation]{prénom}{nom}{émail}` :

- `prénom` : c'est le prénom du tuteur académique.
- `nom` : c'est le nom du tuteur académique.
- `émail` : c'est l'émail du tuteur académique. Normalement, il s'agit d'une adresse en `@univ-tours.fr`.
- `affiliation` : c'est le département dont fait partie le tuteur académique.

La commande `\academicsupervisor` doit être répétée autant de fois qu'il y a de tuteur académique.

Pour le prénom et le nom, vous devez prendre soin d'utiliser les majuscules de façon appropriées.

Dans de nombreux cas, l'affiliation du tuteur peut être déterminée automatiquement grâce à l'utilisation de `\typereport` (cf. [Définir le type de rapport](LaTeX/Typereport)). Dans ce cas, il n'est pas nécessaire de le préciser. S'il est nécessaire de préciser l'affiliation, `affiliation` devra prendre l'une des valeurs suivantes :

- `dae` : Département Aménagement et Environnement
- `dee` : Département Electronique et Energie
- `di` : Département Informatique
- `dii` : Informatique industrielle par apprentissage
- `dms` : Département Mécanique et Systèmes

## Définir les tuteurs entreprise

Pour définir un tuteur entreprise, on utilise la commande `\industrialsupervisor`. La commande admet trois paramètres obligatoires et un paramètre optionnel sous la forme `\industrialsupervisor{prénom}{nom}{émail}` ou `\industrialsupervisor[fonction]{prénom}{nom}{émail}` :

- `prénom` : c'est le prénom du tuteur entreprise.
- `nom` : c'est le nom du tuteur entreprise.
- `émail` : c'est l'émail du tuteur entreprise. Normalement, il s'agit d'une adresse en `@univ-tours.fr`.
- `fonction` : c'est la fonction du tuteur dans l'entreprise.

La commande `\industrialsupervisor` doit être répétée autant de fois qu'il y a de tuteur entreprise.

Pour le prénom et le nom, vous devez prendre soin d'utiliser les majuscules de façon appropriées.

La fonction du tuteur ne doit être précisée que si celle-ci est pertinente et significative dans le cadre du projet.

Dès lors qu'un tuteur entreprise est défini, il est obligatoire de définir l'entreprise associée.

## Définir l'entreprise

Pour définir l'entreprise, on utilise la commande `\company`. La commande admet trois paramètres obligatoires et un paramètre optionnel sous la forme `\company{nom}{adresse}{url}` ou `\company[logo]{nom}{adresse}{url}` :

- `nom` : c'est le nom de l'entreprise
- `adresse` : c'est l'adresse de l'entreprise. Vous pouvez utiliser `\\` pour la couper sur plusieurs lignes si nécessaire.
- `url` : c'est l'adresse du site web de l'entreprise (ou dans le pire des cas, une adresse mail de contact préfixé de `mailto:`).
- `logo` : c'est le chemin vers une image contenant le logo de l'entreprise.

Si le logo de l'entreprise est défini, il sera inséré à divers endroits du document (première page, liste des intervenants, posters) après avoir été redimensionné à une taille appropriée.

Dès lors qu'une entreprise est définie, il est obligatoire de définir au moins un tuteur entreprise.
