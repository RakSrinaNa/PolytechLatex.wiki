# La bibliographie et la Webographie

En LaTeX moderne, les références bibliographiques de votre document sont décrites dans un fichier texte d'extension `.bib`.
Ce fichier peut être dans deux formats différents : au format BibTeX ou au format BibLaTeX (compatible avec le format BibTex). La classe de document `polytech` nécessite que vos références bibliographiques soient au format BibLaTeX.

Pour indiquer à la classe de document `polytech` que vos références sont décrites dans le fichier `biblio.bib`, vous devez ajouter l'une des commandes suivantes dans le préambule de votre document (donc avant la commande `\begin{document}`).
```latex
\bibliography{biblio}
\addbibresource{biblio} % à préférer à la précédente
```
La deuxième forme est a préférer car elle permet à des outils tels que TexStudio de détecter automatiquement que vous utilisez BibLaTeX au lieu de BibTex.

## Les outils

Pour pouvoir utiliser BibLaTeX correctement, vous devez vous assurer que [vos logiciels sont configurés correctement](/Tools). 

## La webographie

Les références du type `online` apparaîtront dans la webographie tandis que les autres apparaîtront dans le bibliographie. 

Pour que les informations soient complètes, n'oubliez pas de remplir le champ `urldate` pour spécifier la date d'accès/de consultation à la ressource au format `YYYY-MM-DD` (`AAAA-MM-JJ`).

## Les annotations de références

Le champ `annote` vous permet de saisir vos notes de lecture sur le document directement au sein de votre fichier de bibliographie. 
Par défaut, ces notes de lecture apparaîtront dans votre rapport, ce qui permettra de valoriser ce travail. 

## Les références bibliographiques doivent être citée

Si une référence bibliographique n'est pas citée, elle n’apparaîtra pas dans votre rapport. 
