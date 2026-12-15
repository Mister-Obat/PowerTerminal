# PowerTerminal · mémoire du projet

PowerTerminal est une application desktop pour les personnes qui pilotent plusieurs projets locaux : commandes réutilisables, terminaux et observation des ports. L'intention est une exécution rapide et lisible, avec un indicateur vert fidèle aux processus réellement actifs. Sources : [README](../README.md), [capacités](features.md), code contrôlé le 14 décembre 2026.

**À préserver** : séparation main/renderer, nettoyage des PTY, fluidité des sorties, absence de scan automatique et de restauration des sessions. Les commandes et `Kill` ont des effets réels sur la machine. Lire les [règles locales](regles-locales.md) avant une intervention ; une demande d'information reste en lecture seule.

[Instructions selon la demande](instructions/index.md)

- Comprendre ce que je permets, mes limites, ou dialoguer en « je » → [capacités](features.md) et [sens, preuves et vérification](verification.md).
- Ajouter un projet, lancer/copier une commande, organiser les favoris ou gérer les ports → [parcours utilisateur](user-flows.md).
- Comprendre ou modifier l'architecture, la configuration ou le packaging → [stack](tech-stack.md) puis [points d'entrée et contrôles](verification.md).
- Retoucher une carte, une modale ou le tableau des ports → [design](design.md) ; les animations décrites sont des intentions à contrôler visuellement.
- Diagnostiquer un incident → [contrôles et limites](verification.md), puis [suivi des tickets](debug/README.md).

Statuts : les fiches historiques décrivent le contrat fonctionnel attendu ; la fiche de vérification distingue les observations statiques des validations runtime encore nécessaires. Pas de nouvelle capacité décidée par cet audit.

- Restaurer les sources et identifier les données privées exclues → [restauration](../RESTORATION.md).
