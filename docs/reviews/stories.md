# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` et `docs/stories.md` (24 stories) à HEAD `a36745d`
(branche `dev`, « docs: fix review majors - s02 1 GB floor, s19 revoked access moved to s20, s21
erases the account »), avec la grille `templates/stories-review-checklist.md`. Revue du
2026-11-30, en contexte neuf, lecture seule, par le sous-agent `stories-reviewer`. Revues
antérieures : `c304072`, puis `0e53f7b`.

- **Intents :** aucun. Le dossier `docs/intents/` n'existe pas, il n'y a pas de tracker, et chaque
  story indique `Source: docs/prd.md`. Le périmètre approuvé est le PRD seul.
- **Aucune source ne manque.**

## Couverture du périmètre

| Fonction du PRD | Couverte par | OK ? |
|---|---|---|
| Comptes : inscription, connexion | s01 | ✅ |
| Suppression du compte et de toutes les données | s21 (et s24 AC11 pour le webhook) | ✅ |
| Comptes admin : gérer les utilisateurs et les logs | s12 (crée le rôle), s22, s23 | ✅ |
| Envoi et lecture du combat log officiel | s02 (envoi, liste, 1 Go), s04, s06 (lecture des chiffres) | ✅ |
| Compatibilité avec le patch (affichage et refus) | s02 AC8-AC9 (refus), s05 (affichage du patch, réglage modifiable) | ✅ |
| Vue détaillée : dégâts, soins, buffs/debuffs, graphiques, familiers, absorptions, surplus de soin | s04, s06, s07, s08, s09 | ✅ |
| Historique de mes logs et progression sur un boss | s02 AC4, s10 | ✅ |
| Accès MCP : lecture du résumé, conseils renvoyés, affichés et gardés | s11, s14 | ✅ |
| Doctrine de coaching : rédigée par l'admin, servie à l'assistant | s12, s13 | ✅ |
| Comparaison entre joueurs du site avec accord (opt-in) | s15 | ✅ |
| Comparaison aux meilleurs joueurs via l'accès Warcraft Logs du joueur (abonnés, site et assistant, secret, supprimé avec le compte, accès invalide ou révoqué) | s19, s20, s21 AC3 | ✅ |
| Abonnement 5,99 €, limite de 3 coachings par semaine, résiliation, paiement refusé, assistant IA non compris | s16, s17, s18 | ✅ |
| Partage sur Discord sans bot, message clair si Discord ne répond pas | s24 | ✅ |

- [x] Chaque fonction du tableau « In scope (core loop) » est livrée par au moins une story.
- [x] Intents liés : sans objet, aucun intent n'existe.

## Périmètre

- [x] Aucune exclusion du PRD n'est modifiée, donc aucune décision d'intent n'est nécessaire.
- [x] Aucune story ne sort du périmètre. Points vérifiés :
  - **s04 AC7 et s06 AC7** : afficher tous les joueurs du log, nommés, est explicitement autorisé
    par le PRD. Ce n'est pas une vue d'équipe.
  - **s20** : un écart en % face aux meilleurs, sans percentile. Ce n'est pas un classement mondial.
  - **s24** : un webhook, pas un bot.
  - **s23 AC2** : le filtre par joueur relève de « gérer les logs », réservé à l'admin. Ce n'est
    pas une recherche entre joueurs.
  - **s18** : les factures sont explicitement laissées hors périmètre.

## Qualité des stories

- [x] Chaque story livre une tranche utilisable de bout en bout, pas une couche technique. s12
  introduit le rôle admin à l'intérieur d'une vraie fonction (la doctrine), ce qui est correct.
- [~] Chaque critère d'acceptation peut devenir un test : presque partout ; s10 est incomplet sur
  un point (constat 1).
- [x] Notes agentiques présentes et utiles partout.
- [x] Complexité notée partout, aucun 5 restant, chaque 4 explique son risque. Le 4 de s02 est
  discutable (constat 2).

## La liste dans son ensemble

- [x] L'ordre des dépendances est exécutable de haut en bas : aucun cycle, aucune référence vers
  une story ultérieure ; chaque dépendance déclarée des 24 stories pointe vers une story plus
  ancienne. Quelques dépendances réelles ne sont pas déclarées (constats 4 et 6).
- [x] Identifiants au format `s<nombre>-<slug>`, uniques, courts (s01 à s24).
- [x] Pas de chevauchement. Les partages entre stories sont explicites et cohérents : refus de
  version (s02) et affichage (s05), limite (s16) et levée pour les abonnés (s17/s18), rôle admin
  (s12) réutilisé par s22/s23, résiliation (s18) réutilisée par s21 AC5.

## Constats

1. **majeur — s10-boss-progress-history.** La progression ne précise pas sur quoi porte la
   comparaison quand le joueur change de personnage ou de rôle.
   - s03 permet plusieurs personnages et un choix par log. s10 compare « mes essais » sur un boss
     et une difficulté, puis affiche un écart en % du chiffre clé (AC1, AC2).
   - Aucun critère n'interdit de comparer un essai DPS à un essai soigneur (un Mage sur un essai,
     un Prêtre soigneur sur le suivant, ou un Druide qui change de spécialisation) : on obtiendrait
     un écart DPS contre HPS sans aucun sens.
   - Ce cas est pourtant explicitement jugé non comparable dans la note de s15. Seul le tank est
     traité (AC5).
   - L'erreur se propage aux écarts réutilisés par s14 AC5 et s24 AC3, et à la mesure de
     l'hypothèse.
   - Il manque un critère testable qui fixe le regroupement (par personnage, par rôle ou par
     spécialisation).
2. **mineur — s02-upload-log-list-fights.** La note 4 est argumentée, mais l'argument contourne la
   justification du PRD (fonction notée 5 pour « format externe, fichiers très volumineux » ; la
   notation à l'aveugle avait aussi proposé 5). Le découpage (s02, puis s04 et s06) est réel et le
   risque bien expliqué, mais s02 porte à elle seule tout le risque de volume (AC7, 1 Go). C'est
   acceptable ; la limite entre 4 et 5 est ici une interprétation.
3. **mineur — s02-upload-log-list-fights.**
   - Aucun critère ne vérifie qu'un combat de donjon Mythique+ porte son niveau de clé, alors que
     s10 AC4 et la définition de « même difficulté » en dépendent.
   - Aucun critère n'exige qu'un log Classic soit refusé, alors que le PRD exclut Classic et
     demande de refuser plutôt que de mal analyser. Que la seule version de format suffise à
     distinguer Classic de Retail est à vérifier en recherche.
4. **mineur — s21-delete-my-account.**
   - Les dépendances déclarées omettent s03 (personnages), s16 (compteur) et s18 (résiliation),
     alors que AC3 et AC5 s'appuient dessus. L'ordre reste bon.
   - Le cas d'un compte administrateur n'est pas traité : que deviennent les versions de doctrine
     dont il est l'auteur (s12 AC5) ? Le dernier administrateur peut se supprimer, alors que s22 AC5
     cherche justement à éviter la perte de tout accès admin.
5. **mineur — s22-admin-manage-users.** Un compte désactivé ne peut plus se connecter (AC2), donc
   ne peut plus exercer lui-même son droit de suppression (s21, RGPD). Aucune autre voie n'est
   indiquée.
6. **mineur — s24-share-fight-discord.**
   - AC11 complète s21, mais s21 n'est pas dans les dépendances déclarées (l'ordre reste bon).
   - Le cas d'un combat de tank n'est pas traité : pas de chiffre clé ni d'écart à publier,
     contrairement à s10 AC5 et s20 AC7.
7. **mineur — s15-compare-with-opt-in.** AC4 fixe le « meilleur chiffre clé » des autres joueurs,
   mais pas lequel de mes propres combats est comparé (celui de la page ouverte, mon meilleur, le
   dernier ?).
8. **mineur — s20-compare-with-top-players.** AC1 parle des « meilleurs joueurs » sans dire
   combien (le meilleur, une moyenne des N premiers ?). Le critère ne devient un test qu'une fois
   ce point fixé ; la note pourrait le renvoyer explicitement à la recherche.
9. **mineur — s06-fight-healing-by-player.** AC1 liste « les joueurs », mais AC7 et le « so that »
   parlent des « soigneurs ». Il faut dire qui figure dans la liste des soins.
10. **mineur — s09-fight-timeline-chart.** « Reste lisible » (AC4) est subjectif. Seule la
    deuxième moitié du critère (l'intervalle s'adapte et est indiqué) se teste.

## Verdict

Aucun problème critique : tout le périmètre du PRD est couvert, rien ne sort des exclusions, et
l'ordre est exécutable.

Un seul problème majeur, s10 : il manque une règle pour ne pas comparer des essais de personnages
ou de rôles différents. C'est lui qui bloque. La correction se fait dans le markdown : un critère
de plus dans s10.

Les problèmes mineurs peuvent être corrigés ou acceptés par le porteur.

Max severity: major
Stories ready: no
