# Chiffrage · Wow Coach V2

## Grille

Grille reprise de WoW AI Coaching (V1), fixée **avant** de chiffrer les stories.

| Complexité | Jours-homme sans IA | Jours-homme avec IA | Pourquoi |
|---|---|---|---|
| 1 | 0,5 | 0,25 | CRUD trivial : un écran, une donnée, presque pas de règle |
| 2 | 2 | 1 | Formulaire, enregistrement et liste : chemin classique, peu d'états |
| 3 | 3 | 1,25 | Logique métier ou plusieurs états : calculs à justifier et à tester |
| 4 | 6,5 | 2,5 | Au-dessus de la référence (4 / 1,5) : format de combat log mal documenté, chiffres qui doivent rester justes face à Warcraft Logs, intégrations externes (MCP avec connexion par compte, API Warcraft Logs, paiement Stripe, Discord) |
| 5 | Interdite : à découper avant de chiffrer (règle de Zero to Prod) | — | — |

Forfait : la Fondation (hors grille, ce n'est pas une story) est chiffrée au forfait — 5 j sans IA, 2 j avec IA.
Écart toléré au recalcul : 10 % · assez strict pour repérer une story mal notée, assez souple pour un arrondi.
TJM (taux journalier) : 450 €.

## Stories

| Story | Complexité | Jours-homme sans IA | Jours-homme avec IA |
|---|---|---|---|
| Fondation | hors grille | 5 (choix de la stack et ADR, mise en place du projet, CI, déploiement, design system) | 2 (idem) |
| s01-sign-up-sign-in | 2 | 2 | 1 |
| s02-upload-log-list-fights | 4 | 6,5 | 2,5 |
| s03-choose-my-character | 2 | 2 | 1 |
| s04-fight-damage-by-player | 3 | 3 | 1,25 |
| s05-patch-compatibility | 2 | 2 | 1 |
| s06-fight-healing-by-player | 3 | 3 | 1,25 |
| s07-player-spell-breakdown | 3 | 3 | 1,25 |
| s08-fight-buffs-debuffs | 3 | 3 | 1,25 |
| s09-fight-timeline-chart | 3 | 3 | 1,25 |
| s10-boss-progress-history | 3 | 3 | 1,25 |
| s11-connect-ai-assistant | 4 | 6,5 | 2,5 |
| s12-admin-write-doctrine | 4 | 6,5 | 2,5 |
| s13-serve-doctrine-to-assistant | 3 | 3 | 1,25 |
| s14-ai-advice-on-fight | 3 | 3 | 1,25 |
| s15-compare-with-opt-in | 3 | 3 | 1,25 |
| s16-ai-coaching-weekly-limit | 3 | 3 | 1,25 |
| s17-subscribe | 4 | 6,5 | 2,5 |
| s18-manage-subscription | 4 | 6,5 | 2,5 |
| s19-my-warcraftlogs-access | 4 | 6,5 | 2,5 |
| s20-compare-with-top-players | 4 | 6,5 | 2,5 |
| s21-delete-my-account | 4 | 6,5 | 2,5 |
| s22-admin-manage-users | 4 | 6,5 | 2,5 |
| s23-admin-delete-log | 3 | 3 | 1,25 |
| s24-share-fight-discord | 4 | 6,5 | 2,5 |
| Total | 24 stories (+ Fondation) | 109 (104 stories + 5 Fondation) | 43,75 (41,75 stories + 2 Fondation) |

Détail des totaux stories : 3 stories notées 2 (6 j / 3 j), 11 notées 3 (33 j / 13,75 j), 10 notées 4 (65 j / 25 j).

En euros, au TJM de 450 € : **49 050 € sans IA** (109 j) · **19 687,50 € avec IA** (43,75 j).

Prix client : 22 500 € (forfait de 50 j × TJM 450 €, entre 19 687,50 € et 49 050 €) · un délai raisonnable, surtout pour mener le produit et le tester après l'avoir déployé.
Recalcul à l'aveugle (jours-homme sans IA) : 104 j pour les 24 stories, Fondation exclue (sous-agent en contexte neuf, sans accès à ce fichier, 2026-11-30), contre 104 j ici · écart : 0 %, dans la tolérance (10 %). Grille fixée avant le chiffrage et jamais modifiée après le recalcul.
