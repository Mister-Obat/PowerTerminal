# Restaurer PowerTerminal

## Sources et prérequis

Cloner le dépôt puis se placer à sa racine. Le dépôt contient les sources, le lockfile npm, les icônes et les illustrations originales de la documentation (environ 2,6 Mo au total). Aucun service externe ni base de données applicative n'est nécessaire.

Cible déclarée : Windows, PowerShell et netstat.exe. Electron 31, Vite 5 et node-pty sont verrouillés par package-lock.json. Utiliser Node.js avec npm ; l'audit du 15 décembre 2026 utilise Node 24.22.3 et npm 11.19.1. Ces versions de contrôle ne prouvent pas la compatibilité du packaging natif sur toute machine.

```powershell
npm ci
npm run dev
```

`npm ci` télécharge les dépendances et Electron si absents du cache. Ne pas recopier node_modules depuis une autre architecture. Une compilation de node-pty peut nécessiter les outils de compilation C++ Windows et Python ; son ABI doit correspondre à Electron 31. Le port de développement est 5656. `start-dev.bat` et `PowerTerminal.vbs` fournissent les lanceurs Windows ; créer un nouveau raccourci local si souhaité.

## Configuration et données privées

Au premier lancement, une configuration vide est utilisée automatiquement. `config.example.json` donne les quatre clés persistées ; copier ce modèle vers `config.json` si une configuration initiale est souhaitée, puis adapter rootPath. Ne pas publier de commandes contenant des secrets.

Le code calcule le chemin avec `../../config.json` depuis le main exécuté : avec dist-electron/main, il s'agit de la racine du checkout. Le chemin en application empaquetée dépend de la disposition produite ; son écriture et sa persistance restent à vérifier. Les logos personnalisés sont référencés par des chemins locaux, sans copie automatique.

Sauvegarde séparée requise pour `config.json` (favoris, commandes, ordre, chemins), logos externes et éventuelles données personnelles dans `Admin/`. Ces éléments locaux sont préservés mais exclus du dépôt. Les dossiers pilotés par l'application ne font pas partie de cette sauvegarde. Aucun modèle IA ou téléchargement de données métier à récupérer.

## Construire et vérifier

```powershell
npm run build
```

Le script exécute Vite puis electron-builder et vise un portable Windows dans `release/`. Les sorties `dist/`, `dist-electron/` et `release/` sont régénérables et exclues. Pour contrôler uniquement la compilation sans packaging : `npx --no-install vite build` après installation des dépendances.

Il n'existe pas de script test/lint. Vérifier ensuite manuellement l'ouverture Electron, un shell de test, son indicateur d'activité et sa fermeture, la persistance des favoris et l'affichage des ports. L'action Kill arrête réellement un processus : réserver le test à un processus jetable choisi. Les contrôles statiques et la compilation ne valident pas ces interactions ni le portable Windows.

Le fichier temporaire de test Electron et le raccourci propre à la machine sont exclus sans suppression locale. La licence AGPL-3.0 est déclarée dans package.json ; le texte complet de licence n'est pas fourni dans l'arbre historique.
