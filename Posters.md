# Les posters

La classe de document `polytech` permet de réaliser facilement deux types de posters (mode portrait, mode paysage) à partir des mêmes informations. Ces posters sont organisés autour de trois fois deux blocs d'informations : 3 blocs de texte et 3 blocs d'images. En fonction du type de poster, ces blocs sont organisés différemment mais contiennent les même informations :

Dans le poster en mode portrait, les blocs sont organisés en deux colonnes de 3 lignes. La colonne de gauche contient les blocs texte alors que la colonne de droite contient les blocs image.

Dans le poster en mode paysage, les blocs sont organisés en trois colonnes de 2 lignes. La première ligne contient les blocs texte alors que la deuxième ligne contient les blocs image.

## Création des blocs texte et image

Pour réaliser vos posters, c'est très simple et la mise en page est automatique. Plusieurs informations de votre document sont réutilisés de manière à éviter de les ressaisir (titre, étudiants, tuteurs...).

Pour définir un couple bloc texte/bloc image, il suffit d'utiliser la commande `\posterblock{titre}{texte}{image}{légende}` dans le préambule avec :

- `titre` : le titre du bloc texte. En général, il est court et tient sur une seule ligne.
- `texte` : le contenu du bloc texte. Il peut contenir n'importe quel contenu textuel (texte, list, tableau...). Pour faire ressortir une partie du texte, vous pouvez utiliser `\textbf{texte}`.
- `image` : le chemin relatif vers une image. Le dimensionnement de l'image est automatique. Vous devez donc faire attention à ce que votre image ne contienne pas de marge. Un poster est destiné à être vu ou imprimé en grande dimension : vous devez privilégier les images vectorielles (PDF) ou les images avec une bonne résolution.
- `légende` : il s'agit du texte de légende qui apparaîtra en dessous de l'image. Ce texte peut s'étendre sur deux lignes au maximum. De plus, si cette légende est vide (`{}`), l'image occupera la place réservée pour la légende et sera donc de taille plus importante.

## Mise en page

La mise en page des posters est automatique. La taille des blocs est déterminée automatiquement. Tous les blocs ont la même taille de manière à se distribuer uniformément sur la page. 

Lorsque vous définissez le titre, le texte et la légende avec `\posterblock`, il est possible qu'il y ait débordement de la zone prévue. Dans ce cas, un rectangle rouge s'affichera en surimpression sur le bloc pour vous l'indiquer et la compilation du document échouera avec une erreur. Dans ce cas, vous devez modifier/reformuler les informations de manière à ne plus avoir cette erreur.

Si vous n'utilisez pas la commande `\posterblock` trois fois, une erreur de compilation apparaîtra.

## Exemple

```latex
\posterblock{Objectifs}{
Lorem ipsum dolor a sit amet:
\begin{itemize}
  \item Vestibulum tincidunt ipsum
  \item In dictum elit condimentum.
  \item Suspendisse ornare orci.
\end{itemize}
Aliquam porta mi ut justo pellentesque porta.
}{polytech/polytech}{dictum elit condimentum}

\posterblock{Mise en \oe{}uvre}{
Mauris consectetur tellus ac ligula pharetra, et auctor mi \emph{fermentum}.  Etiam venenatis augue neque, ac ullamcorper risus sodales sit amet.
\begin{center}
	\begin{tabular}{|c|c|c||c|}
		\hline
		1&2&3&4\\
		\hline
	\end{tabular}
\end{center}
Fusce aliquet sed sapien \textbf{tempor} facilisis. Nunc mi urna, cursus a ullamcorper quis, laoreet id felis.
}{images/fig1}{}

\posterblock{Résultats attendus}{
\begin{itemize}
	\item Quisque \textbf{dictum} diam in feugiat
	\item Proin quam nec, gravida mi
	\item \textbf{\emph{Suspendisse} truc bidul} vehicula magna
	\item Nulla sagittis diam congue sagittis
	\item Donec auctor a non nisi
	\item Vestibulum quis \emph{rhoncus} risus
\end{itemize}
}{images/fig2}{auctor a non nisi}
```
