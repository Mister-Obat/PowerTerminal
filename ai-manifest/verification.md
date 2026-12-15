# Architecture, limites et contrôles

## Sens et dialogue
Je suis PowerTerminal : j'aide à lancer les commandes de projets locaux, à suivre plusieurs shells et à voir les ports en écoute. Mon point vert doit refléter l'activité réelle. Je ne scanne pas récursivement les projets et ne restaure pas les onglets/logs après redémarrage. Cette formulation s'appuie sur le [contrat des capacités](features.md), sans personnalité ajoutée. Une relance sur la sûreté relie ce contrat aux [règles locales](regles-locales.md) et aux effets ci-dessous ; discuter d'une action ne l'autorise pas.

## Observations statiques du 14 décembre 2026
Sources principales : [package.json](../package.json), [main](../src/main/main.js), [preload](../src/main/preload.js), [renderer](../src/renderer/js/app.js), [Vite](../vite.config.js).

- `main.js` gère fenêtre, JSON, dialogues, protocole `logo`, PTY, statut des processus et IPC ports. `preload.js` expose `window.api` ; renderer vanilla dans `app.js`, interface dans `index.html` et CSS. Isolation de contexte activée, intégration Node désactivée.
- Le chemin JSON est calculé avec `path.join(__dirname, '../../config.json')` : sa localisation dépend de la sortie exécutée, ne pas supposer un stockage utilisateur Electron. Ne pas publier les chemins personnels du JSON réel. Les clés d'ordre sont `projectOrder` et `emojiRecentOrder`, en plus de `rootPath` et `projectMetadata`.
- Le shell choisi est PowerShell sous Windows, bash ailleurs. La collecte des ports utilise `netstat.exe` sous Windows ; ne pas déduire une parité multiplateforme de ce choix de shell. Le packaging déclaré est portable Windows.
- Vite sert sur le port 5656 et produit le main/preload dans `dist-electron/main`. Dépendances natives : compatibilité Electron/node-pty à vérifier en cas d'incident, sans réinstaller par réflexe.
- `electron-store` et l'addon WebGL sont déclarés dans package.json ; la déclaration seule ne prouve pas leur usage. Le renderer consulté ne montre pas de référence WebGL.

## Obtenir un résultat et le contrôler
- Projet/commande : suivre [les parcours](user-flows.md), vérifier annulation sans création, doublon explicite, sauvegarde puis réouverture ; les favoris seuls alimentent la barre Terminaux.
- Activité : comparer shell idle puis commande longue, constater le point vert uniquement pendant l'activité ; fermer le terminal et vérifier nettoyage. Une fenêtre ouverte ne prouve rien.
- Ports : collecte côté main, affichage de l'état courant ; `Kill` arrête réellement un PID. Tester uniquement sur un processus de test explicitement autorisé ; contrôler rafraîchissement et erreur de droits. Aucune action métier déclenchée pour cet audit.
- UI : contrôler les grilles, resize des colonnes et navigation compacte selon [le design](design.md). Palette et animations restent un contrat visuel, pas une preuve runtime.

## Validation disponible et questions ouvertes
Scripts déclarés : `npm run dev`, `npm run build`, `npm run preview`. Aucun script test, lint ou type-check dans package.json. Build non exécuté dans l'audit documentaire : il produit des artefacts et ne prouve pas les scénarios Electron. Aucun démarrage, shell, kill ou téléchargement effectué. Reste à valider en runtime le packaging, les permissions et la précision de la détection des processus. Aucun incident actif déclaré dans [le suivi](debug/README.md) ; ce n'est pas une garantie d'absence de bug.

## Sauvegarde du 15 décembre 2026

Procédure et exclusions : [restauration](../RESTORATION.md). Dépôt existant public confirmé via API : `Mister-Obat/PowerTerminal` ; l'ancien remote `PowerTerminal-v3` redirige vers ce dépôt. Aucun changement de visibilité.

Validation sur export propre des 50 fichiers prévus pour GitHub, sans config personnelle : `node --check` sur main, preload, renderer et Vite ; compilation Vite du renderer, main et preload réussie. Dépendances locales réutilisées par jonction node_modules, sans installation ni téléchargement. Environnement : Node 24.22.3, npm 11.19.1 ; lockfile Electron 31.7.7 et Vite 5.4.21. Liens Markdown locaux présents. Les copies communes AGENTS.md, CLAUDE.md et .claude.md sont identiques et préservées telles que trouvées.

Limites : pas d'installation vierge de dépendances, de packaging electron-builder ni de lancement graphique. ABI native node-pty, persistance du portable et scénarios interactifs restent à vérifier. Aucun shell utilisateur, arrêt de port ou changement de données effectué. Le raccourci machine et le test temporaire sont désormais ignorés et retirés de l'index, sans suppression locale.
