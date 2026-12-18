# À propos de l'application Formulaire

* Licence : [AGPL v3](http://www.gnu.org/licenses/agpl.txt) - Copyright Ville de Paris, Région Nouvelle Aquitaine, Région Hauts de France
* Développeur(s) : CGI
* Financeur(s) : Ville de Paris, Région Nouvelle Aquitaine, Région Hauts de France
* Description : Application de création et de gestion de formulaires dans l'OPEN ENT.

## Build le(s) module(s)

```bash
# Pensez à configuer la variable d'environnement TIPTAP_PRO_TOKEN
# dans ~/.bashrc
export TIPTAP_PRO_TOKEN=TOKEN

./build.sh install
```

## Configuration du sous-module Formulaire

<pre>
{
  "config": {
    ...
    "zimbra-max-recipients": ${zimbraMaxRecipients},
    "rgpd-cron": "${rgpdCron}",
    "notify-cron": "${notifyCron}",
    "days-before-notif-closing": "${daysBeforeNotifClosing}",
    "max-responses-export-PDF": ${maxResponsesExportPDF},
    "max-users-sharing": ${maxUsersSharing},
    "theme-platform": "${themePlatform}",
    "node-pdf-generator" : {
        "pdf-connector-id": "exportpdf",
        "auth": "${nodePdfToken}",
        "url" : "${nodePdfUri}"
    }
  }
}
</pre>

Dans votre springboard, vous devez inclure des variables d'environnement :

<pre>
zimbraMaxRecipients = Integer
rgpdCron = String (exemple: 0 0 0 */1 * ? *)
notifyCron = String (exemple: 0 0 0 */1 * ? *)
daysBeforeNotifClosing = Integer
maxResponsesExportPDF = Integer
maxUsersSharing = Integer
themePlatform = String (thème de la plateforme, "default" si absent)
nodePdfToken = String (jeton d'authentification du générateur PDF)
nodePdfUri = String (URL du générateur PDF)
</pre>

Dans ce meme fichier inclure "formulaire" dans la liste "ressourcesApplications"

La configuration de l'export PDF (`node-pdf-generator`) est incluse dans le template `formulaire/backend/deployment/formulaire/conf.json.template` : il suffit de renseigner `nodePdfToken` et `nodePdfUri` dans le springboard.


## Entcore - archive APi import/export

Attention, afin de faire fonctionner les imports d'archives .zip (import gérés par l'entcore),
il faut ajouter les propriétés suivantes dans l'ent-core.json :
Dans le module entcore-archive :
<pre>
{
  "name": "org.entcore~archive~4...",
  "config": {
    ...
    "publicConf": {
      "apps": {
        "formulaire": "fr.openent.formulaire.controllers.FormController|initCreationRight"
      }
    } 
  }
}
</pre>


## Configuration du sous-module Formulaire-public

Le "db-schema" doit être identique à celui du sous-module Formulaire (utilisation de la même base de donnée).

Il utilise aussi `theme-platform` (`${themePlatform}`), comme Formulaire. Aucune autre configuration particulière.