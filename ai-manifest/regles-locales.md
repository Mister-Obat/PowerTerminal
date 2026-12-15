# Règles locales PowerTerminal

Reprises des anciennes entrées racine le 14 décembre 2026 avant leur synchronisation. Elles s'appliquent aux interventions dans ce projet.

- Priorité : correction, vérifiabilité, vitesse, élégance. Réfléchir avant de coder ; solutions éprouvées, robustes et maintenables, alignées avec les patterns présents. Lisibilité, absence d'abstraction et d'optimisation prématurées ; pas de code jouet sauf demande. Supprimer le code mort dans le périmètre autorisé.
- Réutiliser les bibliothèques du projet ; justifier toute dépendance nouvelle. Signaler les incertitudes, aucune hypothèse cachée (ancienne consigne : une question maximum en cas de doute).
- Lire l'index puis les seules fiches pertinentes avant modification. Si une connaissance structurante manque, proposer son ajout à la mémoire avant l'action ; ne pas inventer de pattern ou de dépendance. L'ancienne exception quick-fix évident de moins de dix lignes dispensait de l'alignement préalable, sans autoriser un changement hors demande.
- Avant clôture, exécuter les contrôles pertinents, corriger les blocages et signaler les checks absents ou impossibles. Relire un fichier important avant édition si doute ou session longue, et relire le résultat après modification sensible. Suspecter la troncature d'une sortie incohérente et réduire la cible. Un renommage exige de vérifier types, chaînes, imports dynamiques, réexports, tests et mocks.
- Ne pas lire les fichiers ouverts dans l'IDE sauf demande explicite. Avant commande lourde dans un IDE, contrôler `.vscode/settings.json` ou équivalent : interpréteur, cwd, environnement. Après crash, relire la configuration et diagnostiquer avant relance. Python : préférer `python -m ...` aux lanceurs ambigus.
- Les anciennes entrées autorisent les worktrees de tâches parallèles dans le parent, nommés `projet-agent-01`, etc. Cette préférence reste historique lorsque les règles de l'environnement imposent un autre emplacement ; aucun worktree créé par l'audit.
- Préserver les règles de suivi : ticket si un bug dépasse une session ; clôture uniquement après validation utilisateur, voir [tickets](debug/README.md).

Les règles de navigation génériques des anciennes entrées sont remplacées par les instructions communes. Les connaissances doivent rester confrontées aux sources réelles ; la mémoire ne transforme pas une hypothèse en fait. Cet audit documentaire n'autorise aucun changement du programme.
