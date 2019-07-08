# Créer un module

Cette documentation a pour but de permettre la compréhension de l'organisation générale du code projet. Cette documentation ne ciblera donc pas les points couverts par la documentation de Meteor, disponible [ICI](https://docs.meteor.com)

Vous pourrez trouver un module **d'exemple**, nommé `module_test`, dans le projet.

Les routes sont gérées via le module **kadira:flow-router**
La génération des templates se fait via le module **kadira:blaze-layout**

Nous allons premièrement voir la première façon de générer **automatiquement** un module !

## Création automatique d'un module Client (Script)

Dans le code projet, se trouve un script nommé `create_module.sh`, se trouvant à la racine du projet. Ce script permet de générer une structure automatique de module côté **customer**, c'est à dire créer un module non intégré en standard. Il sera alors utilisable comme module **spécifique**, développé spécialement pour un besoin.

Pour utiliser le script, placez vous à la racine du projet, puis lancez la commande suivante : 

`./create_module.sh module_name`

Cette commande vous permet de lancer le script. `module_name` est à remplacer par le nom de votre module. Le nom que vous allez lui donner est le **nom technique** de votre module. Il est donc **standardisé**, incluant lettres minuscules et underscores **UNIQUEMENT**. Cette convention s'applique pour tout nouveau module créé dans le projet.

Le script se lance et crée votre module. Il crée donc de nouveaux dossiers pour vous et pré-remplis quelques fichiers pour qu'il soit **opérationnel** d'emblée.

Il crée donc : 

* **client/z-customer/<votre_module>** 
* **lib/router/z-customer/<votre_module>** 
* **server/z-customer/<votre_module>** 
* **collections/z-customer/<votre_module>** 

Vous pouvez consulter ces dossiers pour voir ce qui a été généré. Tout le code déjà généré est fonctionnel. Il n'est pas forcément nécessaire de supprimer ce qui a été généré, mais plutôt de l'adapter à ce que vous voulez voir fonctionner. Le code généré **respecte** les standard de développement propre au projet **Twiice**.

Afin **d'inclure ensuite votre module dans le projet** (En gros, le faire apparaître dans le menu principal), reportez vous à la section plus bas, nommée **"Inclure votre module dans les menus".**

Sinon, pour créer manuellement votre propre module : 

Dans le but de créer un module, il est nécessaire de compléter les actions suivantes :

## Création manuelle : Côté client

* **Création du dossier du module** dans le répertoire **client/z-customer**. Il doit contenir un fichier `main.js` à sa racine. Le nom doit être le plus court et concis possible, en minuscules, sans espace, en anglais. Exemple : `test_module`.
* **Charger** le fichier `main.js` du module dans le fichier global `main.js` du dossier **z-customer**. Le fichier du module servira à charger tous les sous-composants de votre module. **Ils ne devront être inclus que par le biais de ce fichier**. *Note :* Pour charger un fichier : `import './module_test/main.js';`
* **Créer un dossier** dans le répertoire **lib/router/z-customer**, **du même nom** que celui donné précédemment dans le répertoire client. Ce répertoire contiendra les `routes` de votre projet. A vous de les organiser par la suite comme il vous semble le plus judicieux. Une fois vos fichiers de routes créés, incluez les dans le projet en les chargeant via le fichier `main.js` du dossier **lib/router/z-customer**.
* Si vous voulez servir des fichiers statiques, vous pouvez les inclure dans le dossier **public/z-customer/<nom_de_votre_module>**.
* Si des fichiers doivent être chargés automatiquement, il est aussi possible de les inclure dans un dossier sous **client/compatibility/z-customer/<nom_de_votre_module>**
* Afin d'ajouter des collections, vous devez créez votre arborescence dans le répertoire général stockant les collections **collections/z-customer/<nom_de_votre_module>**

## Côté serveur

* Si vous souhaitez utiliser les fonctionnalités disponible pour la partie serveur avec Meteor JS, il est nécessaire de créer un dossier **au nom de votre module**, dans la partie `server`, de cette façon : **server/z-customer/<votre_module>**

`TO DO`

## Inclure votre module dans les menus

Lorsque votre module est prêt, il est alors temps de l'inclure dans les menus de votre projet, pour le rendre facilement accessible à vos utilisateurs. Pour cela, il est nécessaire de l'ajouter au fichier de configuration global du projet, défini à la racine de tout le projet : `settings.json`. C'est un simple fichier json, demandant quelques champs obligatoires. Il faut ajouter votre module dans l'objet `customer` si c'est un développement spécifique, ou bien dans `standard` s'il fait partie intégrante du logiciel.

Afin d'inclure votre module, voici un exemple :

```json
            "customer": {
                "module_test": {
                    "name": "Module test",
                    "technical_name": "module_test",
                    "url": "http://localhost:3000/module-test"
                },
                "module_test2": {
                    "name": "Module test 2",
                    "technical_name": "module_test_2",
                    "url": "http://localhost:3000/module-test-2"
                }
            }
```
Une fois le fichier `settings.json` sauvegardé, votre module sera désormais inclut dans le logiciel et ses menus. Essayez !

Révisons rapidement ce que doivent contenir ces champs, en analysant l'objet `module_test` dans `customer`. Cet objet est nommé au nom de votre module dans le répertoire **z-customer**. 

* `name` : Contient le nom réel de votre module. C'est celui qui sera affiché dans le menu.
* `technical_name` : Contient le nom technique de votre module. Ce nom est standardisé sans espaces, autorisant minuscules, chiffres et underscores. Si vous avez généré le module via le script automatisé, ce nom **doit être le même que le nom que vous avez donné au module.**
* `url` : C'est l'url à laquelle sera accessible votre module. Si vous avez utilisé le script automatisé pour la création de votre module, le premier segment de l'url doit être **du même nom que votre module**.

## Inclure votre propre sidebar

Le module que vous avez généré via le script comprend déjà une sidebar fonctionnelle reliée au routes créées elles aussi par le script de génération. Si vous voulez modifier cette sidebar, il est nécessaire d'aller modifier le fichier **client/z-customer/<votre_module>/static/js/data/sidebar.json**. 

Ce fichier comprend une structure `JSON` classique, qui définit les différents liens présents dans votre sidebar.

Cette structure est ensuite **parsée** par une fonction standard afin de construire le menu de façon **automatique**.

# Structure de fichiers / dossiers d'un module

Dans le but de vous guider, on retrouve communément les dossiers suivants dans un module :

**Répertoire client**

* **/<votre_module>/templates** : Contient vos templates, devant être servis à vos clients, et contenant donc votre code HTML. Toutes vos vues doivent **ABSOLUMENT** se trouver dans ce dossier, de sorte à ce qu'elles soient facilement retrouvées et retrouvables. C'est une convention de développement mise en place par l'équipe de **Twiice**.

* **/<votre_module>/static** : Contient généralement les fichiers Javascripts et CSS qui constituent votre module. C'est ici que ces fichiers doivent être ajouté, de sorte à ce qu'ils soient liées uniquement à votre module.

## Créer vos routes

Le routeur utilisé par **Twiice** est [Kadira FlowRouter](https://github.com/kadirahq/flow-router). Ce routeur permet d'ajuster la configuration pour chacun des modules présent dans le projet.

Comme nous l'avions dit, vos routes sont disponibles dans le dossier : **lib/router/z-customer/<votre_module>/routes.js**. Si vous parcourez le fichier, vous pourrez vois que des routes sont déjà disponibles. Afin de comprendre le fonctionnement du routeur, n'hésitez pas à parcourir la documentation officielle du module. 

**Twiice** intègre dans son coeur une gestion des différentes vues pouvant être affichées. Pour l'instant, il intègre un type de vue (Tree, Kanban, Graph ...), un module (Le nom de votre module), ainsi qu'une sidebar. N'hésitez pas à proposer l'ajout de noouvelles sections si le besoin s'en fait sentir. Il est par ailleur possible de modifier l'apparence des vues si besoin.

## Types de vues ?

Dans Twiice, nous voulons que chaque module trouve sa place au sein d'une architecture bien huilée, capable de s'articuler autour de n'importe quel besoin. Pour cela, nous créons donc ce que nous appelons des **types de vues**. Ces types de vues correspondent à un affichage bien particulier d'un seul et unique set de données. 

**Par exemple :** Il est possible de lister vos données dans un tableau reprenant tous les enregistrements que vous avez créés, ligne par ligne. Cette vue s'appelle la vue **Tree**. Un autre type de vue serait la vue **Kanban**, et correspondrait à un affichage de vos données sous le format de cartes (Plus visuel et simple à travailler, avec un potentiel futur de **drag and drop**).
