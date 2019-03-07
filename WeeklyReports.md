# Les comptes rendus hebdomadaires

La classe de document `polytech` permet d'inclure dans votre document des rapports hebdomadaires. Pour cela, il vous suffit d'utiliser avant `\end{document}` la commande `\weeklyreport{date}{contenu}` avec :

- `date` : C'est la date du compte rendus au format `JJ/MM/AAAA`.
- `contenu` : C'est le contenu du rapport. Il s'agit d'un ou plusieurs paragraphes LaTeX pouvant utiliser toutes commandes utilisables sur une page ordinaire à l'exclusion des flottants (figures, tables...).

Un exemple d'utilisation :
```latex
\weeklyreport{30/05/2016}{
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent in euismod justo, a convallis lectus. Nullam fermentum, sapien vel sodales pulvinar, nibh nibh lacinia justo, vel eleifend nisl eros vel risus. Integer nulla odio, accumsan sit amet varius et, ornare a dui. Donec rhoncus lectus nec sapien egestas efficitur at in ante. Ut lacinia quam non sodales dictum. Ut massa lectus, imperdiet imperdiet eleifend congue, placerat in tellus. Vivamus iaculis vehicula malesuada. In et mauris quis mauris vehicula laoreet.

Morbi vel sapien molestie, interdum elit a, tempor turpis. Praesent sed suscipit ex. Pellentesque convallis vestibulum purus, et sodales libero dapibus sit amet. Etiam non vehicula tortor. Cras nisi dolor, vulputate eu arcu eu, rutrum faucibus augue. Donec feugiat dui at molestie hendrerit. Pellentesque condimentum dui vitae metus lacinia, quis hendrerit elit pellentesque. Proin nec felis nibh. Phasellus accumsan odio sit amet porta aliquam. Duis efficitur ligula vel aliquet cursus. Etiam tellus nisl, iaculis vel massa et, posuere tincidunt nibh. Donec congue ex vel tortor rhoncus consequat. Ut aliquet faucibus libero, non venenatis ligula tincidunt et. Cras volutpat varius dignissim. Phasellus quis hendrerit risus, ac aliquet risus.
\begin{itemize}
  \item Aliquam euismod venenatis 
  \item lacus ut pulvinar. 
  \item Etiam vulputate quam vel orci sodales sodales. Sed non odio auctor, dapibus justo a, mattis ipsum. Donec vitae maximus nisl. Donec fermentum rhoncus lacus vel pulvinar. Donec mollis aliquet elit, in sollicitudin purus. Nunc imperdiet ipsum non turpis eleifend maximus. Quisque elementum posuere 
\end{itemize} 
mauris quis gravida. Donec fermentum diam et ligula varius bibendum. Sed a porta lectus. Nulla quis nisl placerat, dignissim mi vel, luctus risus. Vestibulum non lectus odio. Nunc feugiat lectus sed odio egestas semper. Nulla nec est ipsum. Vestibulum blandit laoreet justo nec facilisis. Donec at magna lacus.

Nullam in risus diam. Nunc molestie dapibus placerat. In quis ex mattis eros vestibulum commodo ut aliquet nulla. Aliquam erat volutpat. Nulla facilisis sodales justo, et pellentesque sapien laoreet vel. Quisque ultricies sem sed dui commodo scelerisque. Curabitur vel massa eget dolor consequat lobortis non at neque. Donec lacinia felis vel eros imperdiet, a venenatis velit porttitor. Nulla iaculis suscipit mi, aliquet tempus massa placerat in. Morbi fermentum tortor ipsum, vitae laoreet ante sodales eget.

Sed sed orci lacus. Nulla imperdiet vel ipsum non suscipit. Quisque faucibus, libero et tristique lacinia, nibh ligula ullamcorper ex, a semper eros ex sed lorem. Mauris sit amet nibh enim. Proin consectetur maximus rutrum. Suspendisse euismod cursus ligula, eu congue libero mollis id. Fusce sit amet urna ac sapien luctus maximus. Donec euismod egestas velit, sed mattis tellus volutpat vel. Sed turpis enim, eleifend a velit vitae, rutrum sagittis odio. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Nulla dapibus ligula eu diam molestie, sed viverra nisi feugiat. Cras sit amet dolor sed ante egestas pretium. 
}
```