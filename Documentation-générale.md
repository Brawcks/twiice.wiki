# Structure de fichiers

Dans le but de simplifier l'écriture du projet, et permettre l'aspect modulaire de celui-ci, une convention de développement doit être définie. 

## Arborescence

*  **client/compatibility** : Ce dossier regroupe les fichiers devant être chargés automatiquement, de façon indépendante des autres variables plus globales. La documentation complète est disponible [ici](https://guide.meteor.com/structure.html#special-directories). Le sous-dossier `z-client` doit-être utilisé pour le chargement des modules clients. Sinon, pour tout module **standard**, il faut créer un dossier du nom de ce module.

* **client/z-customer** : Ce dossier regroupe tout les modules clients devant être ajoutés. Ces modules sont les modules **spécifiques**, ne faisant pas partie du standard projet. Le fichier `main.js` présent à l'intérieur doit-être utilisé pour charger les modules.

* **client/standard** : Ce dossier contient tout le code standard du projet. Il charge les différents **modules** standards utilisés pour le fonctionnement du projet. C'est ici que le développement du projet doit s'axer.

* **lib/router** : Contient les routes définies pour le projet. Ces routes sont triées : `customer` ou `z-client`, encore une fois selon qu'elles fassent partie du système standard, ou soient totalement spécifiques. Chacun de ces dossiers contiendra les dossiers de modules ajoutés au projet.

* **public/** : Ce dossier contient tous les fichiers dits "statiques" devant être servis au client. Ces fichiers ne sont pas compilés par meteor.

* **server/** : Ce dossier contient tous les fichiers qui s'exécutent côté serveur.

* **collections/** : Ce dossier contient tous les fichiers définissants des collections, qui ne sont autres que les structures de données.

## Normes d'écritures

`TO DO`

Dans le but d'obtenir un système modulaire, il est absolument nécessaire de ne permettre l'ajout de fonctionnalités, modules, uniquement dans les dossiers définis au-dessus. 

Dans chacun de ces dossiers, on doit **absolument** retrouver des dossiers correspondants au modules ajoutés (ou non). Il sont ensuite chargés via le fichier `main.js` disponible à l'intérieur du dossier de développement concerné.

## Données en base

Les données en base sont créées simplement et tout s'articule autour du module [Simpl-Schema](https://github.com/aldeed/simple-schema-js), dont la documentation est très complète. Je vous invite à la lire complètement, afin de comprendre sur quoi se base ce projet, et comprendre son principe fondamental.

Tout le projet s'articule autour de cette extension.