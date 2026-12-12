# testing — « La retenue »

Appli web (React, TypeScript, Vite, PWA) pour apprendre la retenue aux enfants de 6 à 10 ans. Voir `README.md` pour les commandes (`npm run dev`, `npm test`, `npm run typecheck`, `npm run build`) et l'organisation du code.

## Orchestrateur & The Unlimiter

- L'agent `orchestrateur` (`.claude/agents/orchestrateur.md`) est le point d'entrée pour toute demande globale sur ce dépôt ; il est le relais du superintendant de The Unlimiter et délègue aux agents de `.claude/agents/`.
- Les consignes du superintendant arrivent dans `.unlimiter/inbox.md` (la plus récente en haut) ; l'orchestrateur traite les entrées « à faire » et les marque.
- Rapport obligatoire à la fin de chaque session : un JSON dans `.unlimiter/reports/` (schéma dans `SCHEMA.md`) et une ligne en tête de `.unlimiter/reports/INDEX.md`. Jamais de chiffre inventé : `null` si inconnu.
- Le runner Unlimiter commit, pousse et ouvre la PR ; l'agent ne pousse pas, ne réécrit jamais l'historique ni la branche par défaut, et ne met aucun secret dans un fichier.
