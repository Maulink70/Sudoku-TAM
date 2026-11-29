# CLAUDE.md — Sudoku-TAM

## Règle Vercel

- **Vercel ne sert qu'aux vraies mises en production** (règle de Mauro du 29/11/2026, valable pour tous ses projets, après une journée bloquée par la limite de 100 déploiements) :
  - tous les essais se font **en local** dans la session (compilation, tests, navigateur avec des services simulés) ; on ne met pas en ligne pour « voir si ça marche » ;
  - les **branches de travail ne déploient jamais** : `vercel.json` → `git.deploymentEnabled` avec `ccr-*` et `claude/*` à `false` ;
  - **un lot terminé et testé = une seule mise en ligne** (une seule fusion ou un seul push sur la branche de production) ; les retouches se regroupent, y compris pendant un diagnostic avec Mauro ;
  - avant de mettre en ligne, compter les déploiements du jour (`list_deployments`) : **au-delà de 10 dans la journée pour un projet, s'arrêter et demander à Mauro** ; la limite Vercel (100 par jour, tous projets confondus) bloque toute mise en ligne pendant 24 h.
