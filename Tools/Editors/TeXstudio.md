# L'éditeur TeXstudio

[TeXstudio](http://www.texstudio.org/) est un éditeur de document LaTeX ayant des origines communes avec Texmaker. Certaines fonctionnalités de TeXstudio sont plus avancées et/ou confortables pour l'utilisateur que Texmaker.

## Installation

### Ubuntu 14.04

TeXstudio est disponible via le gestionnaire de programmes mais il s'agit d'une version assez ancienne :
```shell
sudo apt-get install texstudio
```

### Ubuntu 16.04

TeXstudio est disponible via le gestionnaire de programmes mais il ne s'agit pas de la dernière version :
```shell
sudo apt-get install texstudio
```
### Autres cas et versions plus récentes

Vous pouvez télécharger TeXstudio [ici](http://www.texstudio.org/#download)

## Configuration

Pour faire en sorte que TeXstudio fasse le maximum de travail pour vous, vous devez effectuer les configurations suivantes.

### Automatisation des compilations pour générer votre document

Dans le menu `Options`, sous menu `Configurer TeXstudio`, onglet `Production`, mettre `Compilation par défaut` à `Latexmk` : ainsi toutes les étapes nécessaire à la création de votre document seront effectuées automatiquement (pdflatex, biber autant de fois que nécessaire).

### Intégration de BibLaTeX

Dans le menu `Options`, sous menu `Configurer TeXstudio`, onglet `Production`, mettre `Outil de bibliographie par défaut` à `Biber`.

Dans le menu `Bibliographie`, le dernier élément doit être à `Type : Biblatex`.

### Activation de la complétion automatique

Dans le menu `Options`, sous menu `Configurer TeXstudio`, onglet `Complétion`, vous devez cocher :

- algorithm2e, 
- amsmath, 
- amsfonts, 
- amssymb, 
- array,
- biblatex, 
- color, 
- colortbl, 
- enumerate, 
- float, 
- graphicx, 
- hyperref, 
- listings, 
- longtable, 
- lscape, 
- marvosym, 
- multirow, 
- subfig, 
- tabu, 
- tikz, 
- url

### Correction orthographique

Dans le menu `Options`, sous menu `Configurer TeXstudio`, onglet `Contrôle de la langue`, vous devez vérifier les informations.

Dans le menu `Options`, sous menu `Configurer TeXstudio`, onglet `Editeur`, `Correction orthographique` doit être coché ainsi que `Vérification en ligne`.

Sous Ubuntu, pour installer les dictionnaires français, vous pouvez utiliser la commande :
```shell
sudo apt-get install hunspell-fr
```
### Correction grammaticale

La correction grammaticale peut s'appuyer sur des vérifications internes à TeXstudio ou sur [LanguageTool](https://languagetool.org/fr/). Pour activer LanguageTool, [Java 8](https://www.java.com/fr/download/) doit être installé sur votre machine et vous devez [télécharger](https://languagetool.org/fr/) la version autonome de LanguageTool.

Vous devez finalement suivre les étapes suivantes :

- Extraire l'archive LanguageTool à l'emplacement de votre choix
- Vous devez exécuter `languagetool.jar` :
  - Sous Windows : en cliquant dessus
  - Autres : dans une console avec la commande `java -jar languagetool.jar`
- Dans LanguageTool, menu `Vérifier le texte`, sous menu `Options` :
  - cocher la case `Exécuter en tant que serveur sur le port`
  - choisir un port réseau non utilisé sur votre machine (ex: `10048`)
- Dans TeXstudio, dans le menu `Options`, sous menu `Configurer TeXstudio`, onglet `Contrôle de la langue` :
  - URL du serveur : ajuster le contenu (ex: `http://localhost:10048/`)
  - Règles ignorées : FRENCH_WHITESPACE
  - cocher `Lancer LanguageTool s'il ne l'est pas'
  - Modifier `Chemin LT` pour contenir le chemin vers `languagetool.jar` (ex: `/home/seb/LanguageTool-3.3/languagetool-server.jar`)
  - Modifier `Java` de manière à avoir le chemin vers l'exécutable de Java (ex: `/usr/bin/java`)
- Dans TeXstudio, dans le menu `Options`, sous menu `Configurer TeXstudio`, onglet `Editeur`, `Grammaire` doit être coché ainsi que `Vérification en ligne`.

