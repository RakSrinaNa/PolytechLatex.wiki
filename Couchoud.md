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