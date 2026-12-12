# Market Desk — Releases

Dépôt public des installateurs Windows signés et des manifestes de mise à jour de Market Desk.

## Rôle du dépôt

Ce dépôt distribue les versions installables de l’application. Il ne contient pas son code source.

## Artefacts publiés

Chaque release peut contenir l’installateur Windows `.exe`, sa signature `.sig` et le manifeste Tauri `latest.json`. Les fichiers sont joints aux [releases](https://github.com/jdtaccounts-create/warframe-market-desk-releases/releases), pas au dossier de code source.

## Mises à jour

Market Desk récupère le manifeste et les installateurs depuis ce dépôt public. L’application n’a pas besoin d’une connexion GitHub pour vérifier ou télécharger une mise à jour.

## Dépôt source

Le code privé est conservé dans [jdtaccounts-create/warframe-market-desk](https://github.com/jdtaccounts-create/warframe-market-desk). GitHub Actions y construit les installateurs signés et les publie ici.

## Données

Les identifiants et jetons de session Warframe.Market restent sur l’ordinateur dans le Gestionnaire d’identifiants Windows; ils ne sont pas publiés dans ce dépôt.