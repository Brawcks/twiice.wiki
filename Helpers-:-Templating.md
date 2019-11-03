# Helpers côté templates

Lorsque vous travaillez sur les templates, vous aurez parfois le besoin de retravailler les données transmises dans les templates. Par exemple, lorsque vous enregistrez un nouveau document en base, un champ `createdAt` est rempli avec la date et l'heure de création du document.

Elle est alors de cette forme : Sun Nov 03 2019 19:15:22 GMT+0100 (heure normale d’Europe centrale)

Bien entendu, nous ne souhaitons pas afficher la date de cette façon dans nos templates. Pour palier à cela, il est donc possible de définir des Helpers **globaux** , utilisables dans tous les templates du moment qu'ils ont été définis.

Les helpers globaux sont définis dans : `client/standard/tpee/static/js/functions/templatesHelpers.js`

On peut alors travailler pour obtenir un format de date précis. Voici la liste des helpers disponibles actuellement : 

**Dates : **
* `formatDate` : Formate la date de cette façon : DD-MM-YYYY
* `formatDateTime` : Formate la date de cette façon : DD-MM-YYYY HH:mm:ss
* `formatMinutesSince` : Retourne le temps passé en minute depuis l'écriture. S'adapte en heures, puis jours lorsque la valeur le permet.

**Utilisateur : **
* `getCurUsermail` : Retourne l'email de l'utilisateur connecté.

**Librairies : **
* `__` : (Double underscore) Permet l'utilisation de la librairie JS "Underscore JS" (Exemple : `{{#if __.isEqual val1 val2}}` )
