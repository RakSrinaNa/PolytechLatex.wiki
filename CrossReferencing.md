# Les références croisées

LaTeX propose des mécanismes simples permettant de référencer un emplacement du document, que ce soit en terme de numéro de partie, chapitre ou section qu'en terme de numéro de page ou de numéro de figures. Pour pouvoir mettre en oeuvre ce mécanisme, vous devez procéder en deux étapes :

- il faut marquer un emplacement en lui donnant un nom grâce à `\label{nom}`
- il faut référencer cet emplacement via l'une des commandes `\ref{nom}`, `\autoref{nom}`, `\eqref{nom}`, `\pageref{nom}`...

## Nommer/marquer un emplacement avec `\label`

Pour marquer un emplacement, on utilise la commande `\label{nom}`. Pour le faire correctement, vous devez respecter les règles suivantes :

- `nom` peut être composé de lettres non accentuées (`a-z`, `A-Z`), de chiffres (`0-9`) et de symboles `.-+_:`.
- La commande doit être utilisée après l'objet à marquer. Pour marquer un chapitre, elle apparaîtra après `\chapter`. Pour marquer une figure, elle apparaîtra dans l'environnement `figure`.

Lorsque votre document prend de l'ampleur, il peut devenir complexe d'utiliser les références croisées si celles-ci sont nommées n'importe comment. Pour éviter ce problème, il est conseiller de s'imposer des conventions pour le nommage des références. Une forme classique de convention consiste à préfixer le nom par le type d'objet marqué, puis d'utiliser `:`, puis de nommer l'objet par des mots significatifs séparés par `_`. Les sections, sous-sections, sous-sous-sections ont des rôles identiques, il ne sert à rien d'utiliser un préfix différent. Voici quelques exemples :
```latex
\label{fig:transactions}
\label{eq:energie_einstein}
\label{chap:energies}
\label{sec:calculs:preconditions}
\label{sec:calculs:resultats}
\label{part:state_of_the_art}
```

**Dans tous les cas, vous devez éviter les références du type `\label{5.1}` ou tout autre forme numérique.** En effet, le principal avantage des références nommées consiste à s'affranchir des numéros : ceux-ci sont calculés et mis à jours automatiquement par LaTeX. Avec des noms qui ont du sens, il est aisé de réorganiser le document, d'ajouter un chapitre, une section, des figures, des tables sans avoir besoin de se préoccuper des numéros de références.

## Référencer un emplacement

Pour référencer un emplacement, plusieurs commandes sont à votre disposition. Les commandes les plus utiles sont :

- `\ref{nom}` : insère le numéro identifiant l'emplacement (partie, chapitre, section, équation...).
- `\autoref{nom}` : **(recommandé)** identique à `\ref{nom}` mais préfixe le numéro du type de référence (ex: `Figure 1` au lieu de `1`).
- `\eqref{nom}` : insère le numéro de l'équation entre parenthèses.
- `\pageref{nom} : insère le numéro de page.
- `\refchapterof{nom}` : insère le type de chapitre/annexe suivi du numéro correspondant au label donné (ex: `Chapitre 5`, `Annexe B`).

Dans les styles du document, le numéro de chapitre a été retiré des différents identifiants. Ainsi un chapitre peut avoir la Figure 1 et un autre la Figure 1. Les numérotations sont donc locales au chapitre. Lorsque l'on référence un emplacement, si cet emplacement est dans le même chapitre alors le numéro du chapitre est omis. Dans le cas contraire, le numéro du chapitre est automatiquement ajouté.

Pour mieux comprendre l'utilisation et l'effet de ces différentes commandes, voici quelques exemples. 

| Commande de référencement dans le même chapitre | Résultat du référencement | Commande de référencement dans un autre chapitre | Résultat du référencement |
| ---: | :--- | ---: | :--- |
| `\ref{chap:cechapitre}` | 5 | `\ref{chap:autrechapitre}` | 6 |
| `\autoref{chap:cechapitre}` | Chapitre 5 | `\autoref{chap:autrechapitre}` | Chapitre 6 |
| `\refchapterof{chap:cechapitre}` | **ERROR** | `\refchapterof{chap:autrechapitre}` | **ERROR** |
| `\eqref{chap:cechapitre}` | **ERROR** | `\eqref{chap:autrechapitre}` | **ERROR** |
| `\pageref{chap:cechapitre}` | 10 | `\pageref{chap:autrechapitre}` | 18 |

| Commande de référencement dans le même chapitre | Résultat du référencement | Commande de référencement dans un autre chapitre | Résultat du référencement |
| ---: | :--- | ---: | :--- |
| `\ref{appendix:autreannexe}` | B | `\ref{appendix:autreannexe}` | C |
| `\autoref{appendix:autreannexe}` | Annexe B | `\autoref{appendix:autreannexe}` | Annexe C |
| `\refchapterof{appendix:cetteannexe}` | **ERROR** | `\refchapterof{appendix:autreannexe}` | **ERROR** |
| `\eqref{appendix:cetteannexe}` | **ERROR** | `\eqref{appendix:autreannexe}` | **ERROR** |
| `\pageref{appendix:cetteannexe}` | 82 | `\pageref{appendix:autreannexe}` | 89 |

| Commande de référencement dans le même chapitre | Résultat du référencement | Commande de référencement dans un autre chapitre | Résultat du référencement |
| ---: | :--- | ---: | :--- |
| `\ref{eq:eqdanscechapitre}` | **ERROR** | `\ref{eq:eqdansautrechapitre}` | **ERROR** |
| `\autoref{eq:eqdanscechapitre}` | Equation 1 | `\autoref{eq:eqdansautrechapitre}` | Equation 6 (Chapitre 4) |
| `\refchapterof{eq:eqdanscechapitre}` | Chapitre 2 | `\refchapterof{eq:eqdansautrechapitre}` | Chapitre 4 |
| `\eqref{eq:eqdanscechapitre}` | (1) | `\eqref{eq:eqdansautrechapitre}` | (6) (Chapitre 4) |
| `\pageref{eq:eqdanscechapitre}` | 5 | `\pageref{eq:eqdansautrechapitre}` | 24 |

| Commande de référencement dans le même chapitre | Résultat du référencement | Commande de référencement dans un autre chapitre | Résultat du référencement |
| ---: | :--- | ---: | :--- |
| `\ref{fig:figuredanscechapitre}` | 2 | `\ref{fig:figuredansautrechapitre}` | 1 (Chapitre 2) |
| `\autoref{fig:figuredanscechapitre}` | Figure 2 | `\autoref{fig:figuredansautrechapitre}` | Figure 1 (Chapitre 2) |
| `\refchapterof{fig:figuredanscechapitre}` | Chapitre 1 | `\refchapterof{fig:figuredansautrechapitre}` | Chapitre 2 |
| `\eqref{fig:figuredanscechapitre}` | **ERROR** | `\eqref{fig:figuredansautrechapitre}` | **ERROR** |
| `\pageref{fig:figuredanscechapitre}` | 2 | `\pageref{fig:figuredansautrechapitre}` | 8 |

| Commande de référencement dans le même chapitre | Résultat du référencement | Commande de référencement dans un autre chapitre | Résultat du référencement |
| ---: | :--- | ---: | :--- |
| `\ref{subfig:subfiguredanscechapitre}` | 2a | `\ref{subfig:subfiguredansautrechapitre}` | 5c (Chapitre 8) |
| `\autoref{subfig:subfiguredanscechapitre}` | Figure 2a | `\autoref{subfig:subfiguredansautrechapitre}` | Figure 5c (Chapitre 8) |
| `\refchapterof{subfig:subfiguredanscechapitre}` | Chapitre 1 | `\refchapterof{subfig:subfiguredansautrechapitre}` | Chapitre 8 |
| `\eqref{subfig:subfiguredanscechapitre}` | **ERROR** | `\eqref{subfig:subfiguredansautrechapitre}` | **ERROR** |
| `\pageref{subfig:subfiguredanscechapitre}` | 2 | `\pageref{subfig:subfiguredansautrechapitre}` | 42 |

Dans le cas particulier des sous-figures/sous-tables, il existe une commande de référencement supplémentaire : `\subref{nom}`. Cette commande permet d'obtenir le nom du sous-composant.
**Cette commande peut être utile parfois mais vous devez faire attention en l'utilisant car le numéro de figure et de chapitre ne sont pas insérés automatiquement.** 
Une utilisation correcte suppose que la figure associée soit référencée d'une autre manière (`\ref`, `\autoref`).

| Commande de référencement dans le même chapitre | Résultat du référencement | Commande de référencement dans un autre chapitre | Résultat du référencement |
| ---: | :--- | ---: | :--- |
| `\subref{subfig:subfiguredanscechapitre}` | (a) | `\ref{subfig:subfiguredansautrechapitre}` | (c) |
