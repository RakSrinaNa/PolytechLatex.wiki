# Définir une image d'illustration sur la première de couverture

La classe de document `polytech`vous permet de définir si vous le souhaitez une illustration qui apparaîtra sous le titre et le sous-titre sur la première de couverture. Pour cela, il vous suffit de préciser le nom du fichier image (avec ou sans extension) en paramètre de la commande `\reportlogo{fichier}`.

Pour ne pas risquer d'avoir d'erreur, vous devez faire les vérifications suivantes :

- Le chemin et le nom du fichier ne doivent contenir que des lettres (`a-z`, `A-Z`), des points (`.`), des chiffres (`0-9`) et les caractères `+`, `_`.
- Le chemin peut être relatif au répertoire du document LaTeX : dans ce cas, les sous répertoires sont spécifiés par la caractère `/` et non pas `\`.
- Le type d'images accepté est JPEG, PNG et PDF. Vous devez préférer les images vectorielles (PDF) aux images bitmap car l'image sera redimensionnée si nécessaire.
- L'image sera redimensionnée de manière à occuper au maximum 5cm de hauteur tout en ne dépassant pas la largeur de la page. Vous devez vous assurer que l'image aura donc une résolution adaptée à cette utilisation.

Par exemple, si l'image `logo_1ere_couv.png` située dans le sous répertoire `image` doit être utilisée, on écrira
```latex
\reportlogo{image/logo_1ere_couv.png}
```