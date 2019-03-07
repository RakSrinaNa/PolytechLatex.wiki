# Définir le type de rapport

Pour définir le type de rapport, on utilise la commande ```\typereport{type}```.

## Type de rapport spécifique au Parcours des écoles d'ingénieurs Polytech

```type``` prend l'une des valeurs suivantes :

- ```peip1``` : Projet Parcours des écoles d'ingénieurs Polytech 1
- ```peip2``` : Projet Parcours des écoles d'ingénieurs Polytech 2
- ```stagepeip``` : Rapport de stage

## Type de rapport spécifique au Département Électronique et Énergie

```type``` prend l'une des valeurs suivantes :

- ```pcrdee3``` : Projet de conception et de réalisation
- ```pldee3``` : Projet libre DEE3
- ```pcidee4``` : Projet collectif intensif
- ```pldee4``` : Projet libre DEE4
- ```pldee5``` : Projet libre DEE5
- ```pfedee5``` : Projet de Fin d'Études
- ```stagedee3``` : Rapport de stage DEE3
- ```stagedee4``` : Rapport de stage DEE4
- ```stagedee5``` : Rapport de stage de fin d'études DEE5

## Type de rapport spécifique au Département Informatique

```type``` prend l'une des valeurs suivantes :

- ```ppgldi4``` : Projet de programmation et génie logiciel
- ```pcdi4``` : Projet collectif
- ```pasrdi5``` : Projet Architecture, Système et Réseaux
- ```psidi5``` : Projet Systèmes d'Information
- ```prddi5``` : Projet Recherche & Développement
- ```pldi5``` : Projet libre
- ```stagedi3``` : Rapport de stage DI3
- ```stagedi4``` : Rapport de stage DI4
- ```stagedi5``` : Rapport de stage DI5

## Autres types de rapport

```type``` prend l'une des valeurs suivantes :

- ```none``` : Le type de rapport ne sera pas indiqué.
- ```custom``` : Le type de rapport est spécifié en utilisant la commande ```\typereportname{Compte rendu de TP}```

## Valeurs par défaut définies par ```\typereport{type}```

A partir du type de rapport, la classe de document ```polytech``` est capable de définir un certain nombre de valeurs par défaut.
Le type de rapport peut fixer jusqu'à trois valeurs par défaut :

- la formation de rattachement : la commande ```\schooldepartment{dept}``` devient non obligatoire.
- le niveau d'étude des étudiants : il devient possible de ne pas le préciser en définissant les auteurs du document (cf. ci-après)
- le département d'affiliation par défaut des encadrants : il devient possible de ne pas le préciser en définissant les encadrants académiques (cf. ci-après)

| Type de rapport | Niveau d'étude des étudiants | Département d'affiliation des encadrants académiques |
| ---  | --- | --- |
| ```peip1``` | PeiP 1 | |
| ```peip2``` | PeiP 2 | |
| ```stagepeip``` | PeiP 1 | |
| ```pcrdee3``` | DEE3 | DEE |
| ```pldee3```  | DEE3 | DEE |
| ```pcidee4```  | DEE4 | DEE |
| ```pldee4```  | DEE4 | DEE |
| ```pldee5```  | DEE5 | DEE |
| ```pfedee5```  | DEE5 | DEE |
| ```stagedee3```  | DEE3 | DEE |
| ```stagedee4```  | DEE4 | DEE |
| ```stagedee5```  | DEE5 | DEE |
| ```ppgldi4``` | DI4 | DI |
| ```pcdi4``` | DI4 | DI |
| ```pasrdi5``` | DI5 | DI |
| ```psidi5``` | DI5 | DI |
| ```prddi5``` | DI5 | DI |
| ```pldi5``` | DI5 | DI |
| ```stagedi3``` | DI3 | DI |
| ```stagedi4``` | DI4 | DI |
| ```stagedi5``` | DI5 | DI |
