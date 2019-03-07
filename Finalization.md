# Préparation de la version finale de votre document

Pour préparer la version finale de votre document, vous devez effectuer les opérations suivantes dans l'ordre.

## Avertissement

Pour rappel, les avertissements (*warning*) et erreurs (*error*) de compilation sont à explorer du début vers la fin. Une erreur peut en cacher une autre voire en provoquer une autre. 

N'hésitez pas à compiler souvent et à corriger les problèmes au fur et à mesure.

**Ne laissez pas les erreurs/avertissements se cumuler au risque de ne plus vous y retrouver.**

## Etape 1 : les *erreurs* de compilation

Vous devez vérifier qu'il n'y a pas d'*erreur* à la compilation et les corriger le cas échéant. **Les erreurs contenant le mot `Polytech` sont à corriger en premier.**

## Etape 2 : les *avertissements* de la classe de document `polytech`

Les avertissements à la compilation contenant le mot `Polytech` sont faits par la classe de document `polytech`. Ils sont présents pour vous guider vers la solution. **Ces avertissements doivent obligatoirement être pris en compte et résolus.**

## Etape 3 : les `overfull box`

Vous devez vérifier si vous avez des *warning* `overfull box` à la compilation. Si c'est le cas, vous devez essayer de les faire disparaître. Vous trouverez des conseils [ici](Overfullbox).

## Etape 4 : les autres avertissements

Vous devez vérifier si vous avez d'autres warnings et essayer de les corriger.

## Etape 5 : le mode final

Lorsque toutes les étapes précédentes ont été franchies, vous pouvez activer le mode final de la classe de document. Ce mode cachera le cas échéant les `overfull box` que vous n'avez pas réussi à résoudre au risque d'une mise en page incorrecte. Pour cela, il vous suffit d'ajouter l'option `final` à la classe de document.
```latex
\documentclass[final]{polytech/polytech}
```
