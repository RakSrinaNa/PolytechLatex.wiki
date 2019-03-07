# La distribution MiKTeX

La distribution [MiKTeX](http://miktex.org) est une distribution LaTeX pour Windows. Pour pouvoir l'utiliser, vous devez l'installer. Pour télécharger l'installateur, il suffit d'aller [ici](http://miktex.org/download) puis de suivre les étapes de l'installation décrites [ici](http://miktex.org/howto/install-miktex).

## Composants nécessaire pour BibLaTeX

Si MikTeX est installée en version complète alors le programme `biber` est déjà présent sur votre machine. Vous pouvez le vérifier en cherchant l'exécutable `biber.exe` dans le sous répertoire `miktex\bin`.

Si ce n'est pas le cas, il vous suffit d'utiliser l'installateur de packages de MikTeX afin installer `biber`. 

## Remarque importante

La distribution MiKTeX installée contient les outils de base nécessaire pour la compilation/conversion des documents LaTeX. Si un package LaTeX non disponible sur votre machine est nécessaire à la compilation du document, MiKTeX vous proposera de le télécharger automatiquement via une boite de dialogue. Cette installation automatique nécessitera le choix d'un serveur web à partir du quel se fera le téléchargement. **Pour vous permettre d'utiliser ce mécanisme automatique, dans toutes les conditions et quelque soit le réseaux Internet auquel vous êtes connectés, vous devez choisir *manuellement* une adresse de serveur HTTP.** Les adresses FTP sont parfois cloquées par les réseaux.

## Ajout de Perl

Pour pouvoir utiliser pleinement la classe de document ```polytech```, il est nécessaire d'avoir un interpréteur Perl sur votre machine. Le moyen le plus simple est d'installer [Perl for MS Windows](http://strawberryperl.com/).

## Problème de compatibilité entre Biber et Biblatex

Pour réaliser la bibliographie, la classe de document ```polytech``` a besoin de Biber. Pour qu'il n'y ait pas de problèmes, il est nécessaire que les versions de Biber et de Biblatex installées par MikTeX concordent.
Si ce n'est pas le cas, vous aurez une erreur telle que 
```
ERROR - Error: Found biblatex control file version 3.3, expected version 3.2.
This means that your biber (2.6) and biblatex (3.7) versions are incompatible.
```
Cela signifie que MikTeX a installé deux logiciels incompatibles (cas de MikTeX version 2.9.6100). Si une mise à jour de l'installation MikTeX ne résout pas le problème, il vous sera nécessaire de remplacer l'exécutable de Biber par la bonne version. 

La classe de document ``polytech`` contient un sous répertoire avec la bonne version de Biber 2.7 pour BibLaTeX 3.7. Il vous suffit de remplacer l'exécutable ```biber.exe``` se trouvant : 
- dans le cas d'une installation pour un seul utilisateur : ```C:\Users\NOM_UTILISATEUR\AppData\Local\Programs\MiKTeX 2.9\miktex\bin```
- dans le cas d'une installation multi-utilisateurs : ```C:\Program Files\MiKTeX 2.9\miktex\bin``` 