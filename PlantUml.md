**Expérimental**

Grâce à l'utilisation de Latexmk, la classe de document ```polytech``` prend automatiquement en charge les diagrammes UML au format [PlantUML](http://plantuml.com/).

Pour que cela fonctionne, vous devez avoir préalablement :
- installé et configuré Java sur votre machine (la commande ```java -version``` doit être disponible dans une console ```cmd```/```bash```)
- installé et configuré GraphViz sur votre machine (la commande ```dot -?``` doit être disponible dans une console ```cmd```/```bash```)

Les scripts PlantUML doivent avoir une extension ```.uml```. Pour que ces scripts soient automatiquement convertis en image lors de la compilation, vous devez inclure l'image correspondante dans votre document.

Par exemple, en incluant le code suivant dans votre document :
```latex
\includegraphics{diag}
\includegraphics{sub/subdiag}
```
Si les fichiers ```diag.png``` et ```sub/subdiag.png``` sont absents ou s'ils sont plus anciens que les fichiers ```diag.uml``` ou ```sub/subdiag.uml``` alors ils seront créés  par PlantUML à partir des fichiers ```.uml```.