# Game Reading Assistant — Releases

Ce dépôt héberge **uniquement les binaires de release et les manifestes de
mise à jour** de [Game Reading Assistant][app] — il ne contient pas le code
source.

## Pourquoi un dépôt séparé ?

Le code source vit dans un dépôt **privé**. Le mécanisme de mise à jour
intégré à l'app (plugin `tauri-updater`) a besoin d'un endpoint **public**
pour récupérer le manifeste `latest.json` sans avoir à embarquer de jeton
d'accès dans le binaire distribué. Ce dépôt sert donc de **miroir public**
des releases, alimenté automatiquement par la CI du dépôt de code.

## Installation

Récupère la dernière version dans la page **[Releases][releases]** :

- **Windows** : `Game.Reading.Assistant_x.y.z_x64-setup.exe` (installeur NSIS)
- **macOS** : `Game.Reading.Assistant_x.y.z_universal.dmg` (Apple Silicon + Intel)

Premier lancement : tu verras un avertissement de sécurité de l'OS (l'app
n'est pas encore signée par un certificat payant). Sur Windows, clique
**« Informations complémentaires » → « Exécuter quand même »** ; sur macOS,
**clic droit → Ouvrir** la première fois.

## Mises à jour

Une fois installée, l'app détecte les nouvelles versions toute seule :
**Réglages → Général → Mises à jour → Rechercher les mises à jour**. La
signature minisign du manifeste garantit qu'aucun tiers ne peut pousser un
binaire piégé.

## Licence & support

Voir le dépôt de code source pour les détails (accès sur demande).

[app]: https://github.com/Keiturna/game-reading-assistant
[releases]: https://github.com/Keiturna/gra-releases/releases
