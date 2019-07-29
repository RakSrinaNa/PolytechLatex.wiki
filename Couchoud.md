# Listes
Un nouveau moyen de faire des listes plus facilement est avec le package easy list
```latex
\begin{easylist}
@ Niveau 1
@@ Niveau 2
@@@ Niveau 3
@@ Niveau 2
@@ Niveau 2
@ Niveau 1
\end{easylist}
```

Pour faire une liste à puce il suffit d'utiliser `\begin{easylist}[itemize]`.

Pour plus d'info la doc est disponible [ici](https://ctan.org/pkg/easylist?lang=en).

# Images
Pour mettre des images plus facilement il est possible d'utiliser `\img[label]{lien}{caption}{options}`

* Label représente le label de l'image et sera `fig:label`. Il est possible de ne pas mettre les crochets pour ne pas avoir de label et n'avoir que `\img{}{}{}`.
* lien est le lien vers l'image dans un dossier Images. Par exemple si l'image est `Images/monImage.png`, il suffit de mettre `monImage.png`.
* caption est la légende de l'image.
* options sont les options passées à include graphics. Si rien n'est renseigné l'image sera mise de telle sorte que sa largeur corresponde à la largeur de la page. Des options utiles sont `rotate`, `scale`, `width`.

# Arborescence
Le package [dirtree](https://ctan.org/pkg/dirtree?lang=en) a été ajouté.

```latex
\dirtree{%
.1 /.
.2 bin.
.2 home.
.3 jeancome.
.4 texmf.
.5 tex.
.3 jeancomeson\DTcomment{Guillaume}.
.3 jeancomedaughter\DTcomment{Mathilde}.
.2 usr.
.3 bin.
}
```

# Tables
Le package [tabularx](https://ctan.org/pkg/tabularx?lang=en) a été ajouté et permet d'avoir des tableaux avec des colonnes qui complètent la taille d'une page:
```
\begin{tabularx}{\textwidth}{|c|X|}
...
\end{tabularx}
```

# TODOs
Ajout des commandes `\todoo{message}` et `\todooi{message}`.

# Code
Ajout des languages suivants:
*  css
*  json
*  text
*  yaml
*  js
*  docker

# Divers
`\abs{xxx}` pour les valeurs absolues.

`\norm{xxx}` pour les normes.

`\tend{a}{b}`

`\prive{xxx}`

`\parmi{a}{b}`

`\smallo`

`\bigo`

`\cqfd`

Sets mathématiques `\rr` `\kk` `\cc` `\nn` `\zz`

# Blocs d'infos

`\begin{info}{}BLABLA\end{info}`

`\begin{warn}{}BLABLA\end{warn}`

`\begin{important}BLABLA\end{important}`

# Option de classe

Ajout de l'option `noimg` pour retirer les blocs de code et images ajoutées avec \img.