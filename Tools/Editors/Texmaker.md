# L'éditeur Texmaker

[Texmaker](http://www.xm1math.net/texmaker/index_fr.html) est un éditeur multi-plateforme (Windows, GNU/Linux, Mac OS X). 

## Installation

### Sous Windows avec TexPortable

[TeXPortable](../LaTeX/TexPortable) inclut déjà TeXmaker.

### Ubuntu 14.04 et Ubuntu 16.04

Il vous suffit d'utiliser la commande suivante dans un terminal :
```shell
sudo apt-get install texmaker
```

### Autres cas ou installation d'une version plus récente

Il faut aller [ici](http://www.xm1math.net/texmaker/download_fr.html).

## Configuration de TexMaker

Pour que vos documents soient maintenu à jours sous TeXmaker de façon automatique, dans le menu `Options`, sous menu `Configurer TexMaker`, onglet `Commande`, vous devez modifiez la ligne de commande pour Bib(La)TeX comme suit :
```shell
biber %
```

De plus, dans l'onglet `Compilation rapide`, vous devez sélectionner l'option
```
LatexMk + Voir Pdf
```

Votre document sera à jours après chaque compilation.
