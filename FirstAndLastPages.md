La classe de document ```polytech``` est conçue de manière à permettre de générer de façon automatique et standardisée un certain nombre de pages du document :

- la première de couverture incluant entre autres : le titre, le type de rapport, l'année, les auteurs et encadrants,
- la liste des intervenants du projet
- la mise en garde sur la réutilisation du document et de ses versions dérivées
- un descriptif indiquant comment citer le document dans un autre document
- la table des matières
- la liste des figures (si pertinente)
- la liste des tables (si pertinente)
- la liste des algorithmes (si pertinente)
- la dernière de couverture reprenant les informations importantes de la première de couverture auxquelles sont ajoutées le résumé et mots clés en français et en anglais.

Pour pouvoir générer automatiquement ces pages, vous devez indiquer à LaTeX les informations qui lui manque. Pour cela, vous devez utiliser dans le préambule (donc avant ```\begin{document}```) les commandes décrites ci-dessous. Afin d'éviter d'alourdir inutilement ce descriptif, certaines commandes peuvent être omises dans certaines conditions (cf. ci-après).

- [Définir la formation concernée](LaTeX/SchoolDepartment)
- [Définir le type de rapport](LaTeX/Typereport)
- [Définir l'année du projet](LaTeX/Reportyear)
- [Définir le titre et le sous titre](LaTeX/Title)
- [Définir l'image d'illustration](LaTeX/ReportLogo)
- [Définir les intervenants](LaTeX/Members)
- [Définir les résumés et mots clés](LaTeX/AbstractKeywords)
- [Définir un document confidentiel](LaTeX/Confidential)






