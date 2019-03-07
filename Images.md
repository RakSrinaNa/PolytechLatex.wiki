# Les images

Pour inclure des images dans votre document (préférablement dans des figures), vous pouvez utiliser la commande standard `\includegraphics`. La classe de document `polytech` définit trois commandes supplémentaires pour l'insertion d'images :
- `\fitimagetoheight{hauteur}{image}` : inclut l'image en la redimensionnant pour qu'elle ait la hauteur spécifiée.
- `\fitimagetowidth{largeur}{image}` : inclut l'image en la redimensionnant pour qu'elle ait la largeur spécifiée.
- `\fitimagetobox{largeur}{hauteur}{image}` : inclut l'image en la redimensionnant pour qu'elle ait au maximum la largeur et la hauteur spécifiées. L'image utilise le plus de place possible sans déformation.

Remarque : `\textwidth` représente la largeur maximale d'une ligne de texte.