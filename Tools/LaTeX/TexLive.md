# La distribution TexLive

[TexLive](https://www.tug.org/texlive/) est une distribution LaTeX multi-plateforme (Windows, GNU/Linux, Mac OS X). Elle peut être installée de plusieurs façons :

- manuellement en suivant les instructions du [site web](https://www.tug.org/texlive/) **obligatoire sous Ms Windows**.
- via le terminal GNU/Linux

## Installation via le gestionnaire de programmes sous Ubuntu

Pour installer la distribution complète de TexLive sur votre système, il vous suffit de saisir la commande suivante dans une console (`gnome-terminal`, `konsole`, `xterm`...) :
```bash
sudo apt install texlive-full biber
```

### Mise à jours de packages

Pensez à mettre à jour vos packages avec la commande suivante :
```shell
sudo tlmgr install listings
```


