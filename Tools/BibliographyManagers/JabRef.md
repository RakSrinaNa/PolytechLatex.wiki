# Gestion de la bibliographie avec JabRef

Vous pouvez utiliser le logiciel [JabRef](http://www.jabref.org/).

Avant de commencer à gérer votre bibliographie, vous devez configurer JabRef correctement. 

## Activation de l'encodage UTF-8

Dans le menu `Option`, sous menu `Preference`, section `General` : il suffit de modifier `Default encoding` à la valeur `UTF-8`.

Si vous avez créé un fichier avant de faire cette configuration ou si vous avez repris un fichier de références existant, JabRef ignorera l'encodage de la configuration. En effet, l'encodage réel du document est indiqué en début de fichier et utilisé par JabRef à l'ouverture d'un fichier. 

Si vous devez changer l'encodage d'un fichier existant, il vous suffit de supprimer la ligne `% Encoding: ISO8859_1` se trouvant en début de fichier. Lors de la prochaine ouverture et du prochain enregistrement du fichier, l'encodage UTF-8 sera utilisé.

## Activation du mode BibLaTeX

Par défaut, JabRef fonctionne en mode BibTex. Pour activer toutes les fonctionnalités spécifiques à BibLaTeX, il vous suffit dans le menu `Option`, sous menu `Preference`, section `Advanced`, de cocher la case `BibLaTeX mode`.

Après redémarrage, lors de la création d'une référence, vous aurez beaucoup plus de choix tel que `online` permettant de référencer une ressource web. Les références du type `online` apparaîtront dans la webographie. N'oubliez pas dans ce cas de remplir le champ `urldate` pour spécifier la date d'accès à la ressource au format `YYYY-MM-DD` (`AAAA-MM-JJ`).

## Activation des annotations de références

Pour avoir accès au champs `annote` lors de l'édition d'une entrée bibliographique, il vous suffit d'aller dans le menu `Options`, sous menu `Set up general fields` et d'ajouter la ligne `Annote:annote`.

Le champs `annote` sera dès lors disponible pour saisir vos notes de lecture.
