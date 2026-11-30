# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` et `docs/stories.md` (24 stories) à HEAD `27f429b` (branche
`dev`, « docs: initial lot for DPS only - healers (s06) moved after s14 »), avec la grille
`templates/stories-review-checklist.md`. Révision et arbre propre vérifiés par l'appelant
(`git rev-parse` et `git status`), le relecteur n'ayant pas de shell. Revue du 2026-11-30, en
contexte neuf, lecture seule, par le sous-agent `stories-reviewer`, sans lire les revues
précédentes. Revues antérieures : `c304072`, `0e53f7b`, `a36745d`, `891e204`, `a0c1502`,
`1adce8e`, `cc4ff08`.

- **Aucun intent** : ni dossier `docs/intents/` ni tracker ; les 24 lignes `Source:` pointent vers
  `docs/prd.md`. Le seul mot « intent » est une note de s18 (« tant qu'un intent ne l'ajoute
  pas »), qui ne renvoie à aucune source.
- **Aucune source ne manque.**

## Couverture du périmètre

| Fonction du PRD | Couverte par | OK ? |
|---|---|---|
| Comptes : inscription, connexion | s01 | ✅ |
| Suppression de mon compte et de toutes mes données | s21 (et s24 AC11 pour l'adresse du webhook Discord) | ✅ |
| Comptes admin : gérer les utilisateurs et les logs | s12 (rôle admin), s22 (utilisateurs), s23 (logs) | ✅ |
| Envoi et lecture du combat log Retail (noté 5 au PRD) | s02 (envoi et liste), s04 (dégâts), s06 (soins) ; découpage explicite | ✅ |
| Compatibilité avec le patch : affichage et refus clair | s02 AC8/AC9 (refus), s05 (patch affiché, configuration) | ✅ |
| Vue détaillée : dégâts, soins, buffs/debuffs, graphiques, familiers, absorptions, surplus | s04, s06, s07, s08, s09 (HPS dans le temps : s06 AC9) | ✅ |
| Historique de mes logs et progression sur un boss | s02 AC4, s10, s14 AC5 | ✅ |
| Accès MCP : lecture du résumé, conseils affichés et gardés | s11, s14 | ✅ |
| Doctrine de coaching servie, rédigée par l'admin | s12, s13 | ✅ |
| Comparaison avec les joueurs du site, avec accord (opt-in) | s15 (et s21 AC4, s22 AC2) | ✅ |
| Comparaison aux meilleurs de ma spé : abonnés, accès Warcraft Logs du joueur, jamais affiché en clair, supprimé avec le compte, accès invalide ou révoqué, lisible par l'assistant | s19, s20 (AC6, AC8), s21 AC3 | ✅ |
| Abonnement 5,99 €, 3 coachings/semaine, résiliation, paiement refusé, assistant IA non compris | s16, s17 (AC2, AC8, AC11), s18 | ✅ |
| Partage sur Discord sans bot, message clair si Discord ne répond pas | s24 | ✅ |

- [x] Chaque fonction du tableau « In scope (core loop) » est livrée par au moins une story.
- [x] Intents liés : sans objet.

## Périmètre

- [x] Aucune exclusion du PRD n'est modifiée, donc aucune décision d'intent n'est nécessaire.
- [x] Aucune story ne dépasse le périmètre. Points vérifiés :
  - **Pas de classement mondial** : s20 affiche une moyenne des 10 meilleurs et un écart en %, sans
    percentile ni liste classée.
  - **Pas de vue d'équipe** : s04, s06 et s07 affichent tous les participants nommés, ce que le PRD
    autorise explicitement dans sa contrainte opt-in.
  - **Pas de bot Discord** : s24 passe uniquement par un webhook.
  - **Doctrine réservée à l'admin** : s12 AC2.
  - **Pas de clé Warcraft Logs côté site** : note de s19.
  - **Pas de rôle coach** : s15 AC5 et AC8.

## Qualité des stories

- [x] Chaque story est une tranche livrable de bout en bout, pas une couche technique. Le rôle admin
  naît dans s12, qui a une vraie valeur ; le contrôle de version naît dans s02.
- [x] Chaque critère d'acceptation peut devenir un test ; deux formulations sont floues (s07 AC3,
  s09 AC4).
- [x] Les notes pour l'agent sont présentes dans les 24 stories.
- [x] La complexité est notée partout. Aucun 5 n'est resté entier (le 5 du PRD est découpé en s02,
  s04 et s06). Chaque 4 énonce son risque (s02, s11, s12, s17, s18, s19, s20, s21, s22, s24).

## La liste dans son ensemble

- [x] **L'ordre des dépendances est exécutable**, contrôlé dans l'ordre du fichier (s01, s02, s03,
  s04, s05, s07, s08, s09, s10, s11, s12, s13, s14, s06, s15 … s24) : toute dépendance déclarée
  apparaît avant la story qui l'utilise, aucun cycle, et s06 placée après s14 est documentée et
  cohérente (ses cinq dépendances la précèdent). Les renvois vers des stories plus loin (s03 vers
  s20, s04 AC7 vers s15, s19 vers s21) sont informatifs.
- [x] Ids bien formés (`s<number>-<slug>`), uniques et stables ; s01 à s24 apparaissent chacun une
  fois.
- [x] Pas de chevauchement réel ; zones partagées délimitées : s02/s05, s04 AC7/s15 AC5, s19 AC2/s20
  AC8, s21/s22 AC7, s16/s17/s18 (compteur).

## Constats

1. **minor — s02 (et s03, s04) — log sans « journalisation avancée ».** Aucun critère ne couvre un
   log enregistré sans le mode « combat log avancé », alors que s04 s'appuie sur ce mode pour
   rattacher les familiers, que s03 AC3 l'utilise pour lire la spécialisation, et que le PRD exige de
   refuser plutôt que d'afficher des chiffres faux. Il faut un critère qui refuse ce log ou qui
   avertit clairement. C'est le constat le plus utile à corriger.
2. **minor — s02 — exclusion « autres versions que Retail ».** Aucun critère ne dit explicitement
   qu'un log Classic est refusé ; AC8 ne le couvre que si les versions de format Retail et Classic
   ne se recoupent jamais, ce que le relecteur ne peut pas affirmer.
3. **minor — s05 (note) — affirmation à vérifier.** La note dit qu'un combat log ne porte « jamais »
   le numéro de patch ; l'en-tête des logs Retail récents contiendrait aussi `BUILD_VERSION` et
   `PROJECT_ID` (souvenir non certain du relecteur). À renvoyer en recherche plutôt que poser comme
   un fait ; les critères de s05 restent valables dans les deux cas.
4. **minor — s06 — taille et note sous-estimées.** 12 critères, cinq écrans déjà livrés touchés, et
   les pièges qui justifiaient le 4 du PRD (absorptions, surplus), pour une note de 3. La note
   renvoie le découpage au plan, alors qu'il relève de cette étape : couper en « soins du combat »
   puis « le soigneur dans les écrans existants », ou passer la note à 4 avec son risque.
5. **minor — s07 AC3 — critère imprécis.** « Les coups critiques sont distingués » ne dit pas ce qui
   est affiché (nombre, taux, ou dégâts critiques).
6. **minor — s09 AC4 — règle absente.** « L'intervalle s'adapte à la durée du combat » ne donne pas
   la règle d'adaptation.
7. **minor — s08 — choix non signalé comme décision.** s08 retient les buffs reçus et les debuffs
   posés par le joueur, pas les debuffs subis (souvent les mécaniques du boss, utiles au coaching).
   Défendable, mais pas noté comme validé par le porteur.
8. **minor — s17 — exclusion « autres moyens de paiement que la carte »** absente des critères et des
   notes ; un parcours Stripe peut proposer d'autres moyens par défaut.
9. **minor — s15, s20, s24 — dépendance à s06 non déclarée.** Elles s'appuient sur le HPS comme
   chiffre clé d'un soigneur ; l'ordre reste correct puisque s06 les précède.
10. **minor — s21 — liste de dépendances incomplète** : s20 n'y figure pas, alors qu'elle peut
    conserver des données liées au compte. La clause générale d'AC3 couvre le cas.
11. **minor — s22 AC1 — compte non identifiable.** La liste admin ne donne pas ce qui identifie un
    compte (e-mail ou autre), ce qui rend AC7 (« à la demande du titulaire ») difficile à exécuter.
12. **minor — s24 AC3 — formulation ambiguë.** « Mon dernier conseil » : sur ce combat, ou le dernier
    tout court ? AC4 laisse penser au premier sens ; il faut l'écrire.

## Verdict

Le découpage couvre tout le périmètre du PRD, ne déborde sur aucune exclusion et s'exécute dans
l'ordre du fichier. Il ne reste que des précisions mineures, dont la plus utile est le constat 1
(log sans journalisation avancée).

Max severity: minor
Stories ready: yes
