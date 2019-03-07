# Exemple mininum

```latex
\documentclass{polytech/polytech}
% zone du préambule

\typereport{peip1}

\reportyear{2016-2017}

\title{Exemple de rapport}

\student{Jean-Noël}{Dupont}{jn.dupont@example.com}
\student{Pierre}{Dupond}{pierre.dupond@example.fr}

\academicsupervisor[di]{Alphonse}{Marcel}{a.marcel@example.fr}
\academicsupervisor[dms]{Huber}{Saint}{saint.hubert@example.fr}

\motcle{exemple}
\motcle{\LaTeX}
\resume{Ceci est le résumé du rapport en quelques lignes.}

\keyword{example}
\motcle{\LaTeX}
\abstract{This is an example of an abstract for the report.}

\posterblock{Constat}{Plein de truc sont à améliorer dans ce projet}{images/modeemploi}{}
\posterblock{Solution}{Il y en a plein :
\begin{itemize}
	\item la première
	\item la deuxième
\end{itemize}
}{images/fig1}{}

\posterblock{Conclusion}{Tout marche nickel}{images/fig2}{Ma légende}

\addbibresource{biblio}

\begin{document}
% zone du contenu du document
\end{document}
```

* [Résultat](document.pdf)
* [Sources](document.zip)
