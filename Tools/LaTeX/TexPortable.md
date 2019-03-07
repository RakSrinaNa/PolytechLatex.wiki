# TexPortable

[TexPortable](https://symera.de/texportable/) est un ensemble d'outils pour Windows incluant :
* la distribution [MikTex](Tools/LaTeX/MiKTeX)
* l'éditeur [TexMaker](../Editors/TexMaker)
* le visualiseur de fichiers PDF [SumatraPDF](http://www.sumatrapdfreader.org/free-pdf-reader-fr.html)

## Téléchargement et installation

Pour télécharger la dernière version de TexPortable, il faut aller [ici](https://symera.de/texportable/texportable-download).

Ces outils sont organisés de manière à ne pas nécessiter d'installation, ni de droits administrateurs. Par conséquent, au lancement de l'exécutable, vous indiquer uniquement dans quel répertoire (par exemple `U:\`) vous souhaitez que les fichiers soient stockés. Après extraction, le répertoire `U:\TexPortable` contiendra tous les fichiers de TexPortable. Vous pouvez déplacer/copier ce répertoire n'importe où y compris sur clé USB si vous souhaitez pouvoir faire du LaTeX n'importe où.

## Composants nécessaire pour BibLaTeX

TexPortable contient déjà tout ce qu'il faut. Vous n'avez pas d'action supplémentaire à faire.

## Lancement de l'éditeur 

Pour lancer l'éditeur TexMaker, il vous suffit d'exécuter le programme `TexPortable.exe` du répertoire `U:\TexPortable`. **Attention : vous ne devez pas exécuter TexMaker directement.**

Après exécution de `TexPortable.exe`, TexMaker est exécuté et vous pouvez accéder si nécessaire à MikTeX dans les icônes de la barre des tâches.

## Remarque importante

La distribution MiKTeX contient les outils de base nécessaire pour la compilation/conversion des documents LaTeX. Si un package LaTeX non disponible sur votre machine est nécessaire à la compilation du document, MiKTeX vous proposera de le télécharger automatiquement via une boite de dialogue. Cette installation automatique nécessitera le choix d'un serveur web à partir du quel se fera le téléchargement. **Pour vous permettre d'utiliser ce mécanisme automatique, dans toutes les conditions et quelque soit le réseaux Internet auquel vous êtes connectés, vous devez choisir *manuellement* une adresse de serveur HTTP.** Les adresses FTP sont parfois cloquées par les réseaux.

