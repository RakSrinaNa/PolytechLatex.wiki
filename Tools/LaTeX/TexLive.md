# La distribution TexLive

[TexLive](https://www.tug.org/texlive/) est une distribution LaTeX multi-plateforme (Windows, GNU/Linux, Mac OS X). Elle peut être installée de plusieurs façons :

- manuellement en suivant les instructions du [site web](https://www.tug.org/texlive/) **obligatoire sous Ms Windows**.
- via le gestionnaire de programmes sous GNU/Linux et Mac OS X

## Installation via le gestionnaire de programmes sous Ubuntu 14.04

Pour installer la distribution complète de TexLive sur votre système, il vous suffit de saisir la commande suivante dans une console (`gnome-terminal`, `konsole`, `xterm`...) :
```bash
sudo apt-get install texlive-full biber
```

### Mise à jours de packages

Ubuntu 14.04 utilise TexLive 2014. Dans cette version le package `listings` est trop ancien. Vous devez le mettre à jours avec la commande suivante :
```shell
sudo tlmgr install listings
```

## Installation via le gestionnaire de programmes sous Ubuntu 16.04

Pour installer la distribution complète de TexLive sur votre système, il vous suffit de saisir la commande suivante dans une console (`gnome-terminal`, `konsole`, `xterm`...) :
```shell
sudo apt-get install texlive-full 
```

### Biber

Pour installer `biber` il vous suffit de saisir la commande suivante dans une console (`gnome-terminal`, `konsole`, `xterm`...)  :
```shell
sudo apt-get install biber
```

