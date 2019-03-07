# Les mails, adresses web et URL en général

## Cas des adresses web et URL en général

Avant de faire apparaître une URL ou une adresse web dans votre document, vous devez vous poser la question de savoir si celle-ci ne serait pas mieux en tant que [référence webographique](Bibliography). Si ce n'est pas le cas, il est recommandé d'utiliser les commandes suivantes :

- `\url{monurl}` : insère `monurl` avec le style url et rend le lien cliquable. La cible du clic est `url`
- `\href{url}{texte}` : insère le texte `texte` et le rend cliquable. La cible du clic est `url`

Pour que le clic soit fonctionnel, il faut que `url` soit un lien valide (`http://`, `https://`...).

## Cas des adresses mails

Pour faire apparaître une adresse mail dans votre document, il suffit d'utiliser les mêmes commandes que précédemment. Si vous souhaitez que l'adresse mail soit cliquable, vous devez privilégier d'une des formes ci-dessous :
```latex
\href{mailto:jean.dupond@example.com}{\nolinkurl{jean.dupond@example.com}}
\href{mailto:jean.dupond@example.com}{Contact}
