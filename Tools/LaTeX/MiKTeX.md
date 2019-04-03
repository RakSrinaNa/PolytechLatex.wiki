# La distribution MiKTeX

La distribution [MiKTeX](http://miktex.org) est une distribution LaTeX pour Windows. Pour pouvoir l'utiliser, vous devez l'installer. Pour télécharger l'installateur, il suffit d'aller [ici](http://miktex.org/download) puis de suivre les étapes de l'installation décrites [ici](http://miktex.org/howto/install-miktex).

## Composants nécessaire pour BibLaTeX

Si MikTeX est installée en version complète alors le programme `biber` est déjà présent sur votre machine. Vous pouvez le vérifier en cherchant l'exécutable `biber.exe` dans le sous répertoire `miktex\bin`.

Si ce n'est pas le cas, il vous suffit d'utiliser l'installateur de packages de MikTeX afin installer `biber`. 

## Mises à jour

Penser à effectuer la mise à jour de packages dans l'onglet `Updates` de l'utilitaire de configuration. 

## Remarque importante

La distribution MiKTeX installée contient les outils de base nécessaire pour la compilation/conversion des documents LaTeX. Si un package LaTeX non disponible sur votre machine est nécessaire à la compilation du document, MiKTeX vous proposera de le télécharger automatiquement via une boite de dialogue. Il est possible de télécharger automatiquement les packages en changeant la configuration:
![miktex-console_admin_uPJcQEmBhX](uploads/583bcf5a30e09b5c4c949bb6fd9c725f/miktex-console_admin_uPJcQEmBhX.png)
