# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` introduit par `ec4daef` (`docs: prd`), `docs/stories.md` par
`2235294` (`docs: stories`). HEAD = `refs/heads/dev` @ `2235294`, `main` @ `35db23a`.
Revue du 2026-11-30. Aucun intent lié (`Intent source: repo`, `docs/intents/` inexistant) : les
24 stories portent `Source: docs/prd.md`.

## Perimeter coverage

| PRD feature (In scope) | Covered by | OK? |
|---|---|---|
| Comptes utilisateur : inscription, connexion | s01-sign-up-sign-in | ✅ |
| Suppression de mon compte et de toutes mes données | s21-delete-my-account | ✅ |
| Comptes administrateurs : gérer les utilisateurs et les logs | s12 (rôle admin), s22-admin-manage-users, s23-admin-delete-log | ✅ — mais aucune AC ne donne à l'admin la **vue** des logs (finding 6) |
| Envoi et lecture du combat log officiel (noté 5 au PRD) | s02-upload-log-list-fights (4) + s04 / s06 / s07 / s08 / s09 | ✅ le 5 est découpé |
| Compatibilité avec le patch | s05-patch-compatibility | ✅ — version de format affichée, pas le patch du jeu (finding 4) |
| Vue détaillée d'un combat : dégâts, soins, buffs/debuffs, graphiques | s04, s06, s07, s08, s09 | ✅ |
| Historique de mes logs et progression sur un même boss | s02 AC4/AC5, s10-boss-progress-history | ✅ |
| Accès MCP pour l'assistant IA (résumé + conseils gardés) | s11-connect-ai-assistant, s14-ai-advice-on-fight | ✅ |
| Doctrine de coaching servie, éditée par l'admin | s12-admin-write-doctrine, s13-serve-doctrine-to-assistant | ✅ |
| Comparaison entre utilisateurs opt-in | s15-compare-with-opt-in | ✅ — restriction classe+spé non demandée (finding 11) |
| Comparaison aux meilleurs de ma spé (abonnés, accès du joueur) | s19-my-warcraftlogs-access, s20-compare-with-top-players | ✅ |
| Abonnement 5,99 €/mois, 3 coachings/semaine sans abonnement | s16-ai-coaching-weekly-limit, s17-subscribe, s18-manage-subscription | ✅ |
| Partage sur Discord | s24-share-fight-discord | ✅ |

- [x] Every feature of the PRD "In scope (core loop)" table is delivered by at least one story
- [x] Every linked intent is accepted and its outcome covered — sans objet : aucun intent

## Scope

- [x] Any change to a PRD exclusion has an explicit approved intent decision — **aucune exclusion
  touchée** : pas de rankings/percentiles, pas de replay, pas de live logging, pas de clé API côté
  site (s19 l'interdit explicitement), pas de bot Discord (s24), pas de rôle coach ni de vue raid,
  doctrine éditée par l'admin seul (s12 AC2), aucun niveau d'abonnement supplémentaire
- [x] No story goes beyond the perimeter — `s03-choose-my-character` n'est pas une ligne du tableau
  du PRD mais un prérequis implicite de « mes chiffres / ma progression / ma comparaison » :
  admissible

## Story quality

- [x] Each story is an end-to-end shippable slice, not a technical layer — aucune story « base de
  données », « API » ou « parseur » : le parseur naît dans s02, le rôle admin dans s12, le serveur
  MCP dans s11
- [ ] Every acceptance criterion can become a test — plusieurs seuils non fixés (findings 7, 8)
- [x] Agentic notes present and useful — présentes dans les 24 stories, pièges nommés
  (`SPELL_SUMMON`, `SPELL_ABSORBED`, recouvrement de buff, quota concurrent)
- [x] Complexity scored; no unsplit 5; every 4 states its risk — aucun 5 ; les sept 4 (s02, s04,
  s06, s11, s17, s18, s20) portent tous un « Risque (4) » explicite

## The list as a whole

- [x] Dependency order executable: no cycle, no forward reference — toute dépendance déclarée pointe
  vers un numéro inférieur, aucun cycle. Une seule référence avant dans une AC : s17 AC8 → s18
  (finding 1)
- [x] Ids well-formed (`s<number>-<slug>`), unique and stable — s01 à s24, format respecté, aucun
  doublon
- [x] No overlap or duplication between stories — s16 (compteur) / s17 (levée) et s12 (rôle admin) /
  s22 (réutilisation) sont complémentaires, pas redondants

## Findings

1. **major — s17-subscribe, AC8.** « Tant que la résiliation (s18) n'est pas livrée… accès restreint
   aux comptes explicitement autorisés » est une règle de mise en production glissée dans un critère
   d'acceptation : elle devient un **test gelé que s18 doit contredire**, alors qu'aucune AC de s18
   ne couvre la levée de la restriction (seule une note l'évoque). Elle substitue aussi « s18
   livrée » à la vraie condition du PRD (statut juridique pas encore en place), et introduit une
   notion de « comptes explicitement autorisés » là où le PRD affirme que seuls les rôles joueur et
   admin existent.

2. **major — s04 AC1 et s06 AC1, contre la contrainte RGPD du PRD et s15 AC4.** Les deux affichent
   **tous** les joueurs d'un combat. Le PRD contraint : « les combats d'un joueur ne sont visibles
   par d'autres utilisateurs qu'avec son accord explicite (opt-in) », et s15 AC4 dit qu'un joueur
   non opt-in n'apparaît « sous aucune forme ». **Aucune AC ne tranche le cas d'un autre utilisateur
   du site présent dans mon log** : la règle sera improvisée en recherche ou au plan. Décision
   produit à prendre avant de planifier s04.

3. **minor — s05-patch-compatibility, ordre.** s05 dépend de s02 et s04, donc s04 peut être en
   production sans contrôle de version et afficher des chiffres faux. La note l'assume, mais la
   contrainte du PRD est précisément la confiance dans les chiffres : placer s05 avant s04, ou
   fusionner son refus dans s02.

4. **minor — s05 AC1.** Le PRD promet « le site affiche **le patch du jeu** avec lequel ses chiffres
   sont compatibles » ; l'AC n'affiche que la version du format de combat log
   (`COMBAT_LOG_VERSION`). Les deux ne sont pas la même information pour un joueur.

5. **minor — s22 et s23, dépendances incomplètes.** s22 AC1 suppose l'état d'abonnement (s17) et AC2
   les appels d'assistant (s11) ; s23 AC1 suppose les comparaisons (s15), AC2 les conseils (s14),
   AC3 la progression (s10). L'ordre reste exécutable (numéros inférieurs), mais les listes de
   dépendances doivent le dire.

6. **minor — s23-admin-delete-log.** Le PRD demande à l'admin de « gérer les utilisateurs **et les
   logs** » : aucune AC ne lui donne la vue ou la recherche des logs, la story démarre au retrait.
   AC4 est aussi mal tournée (« un compte joueur ne peut pas retirer le log d'un autre joueur ») :
   la règle à tester est que le retrait admin est refusé à **tout** compte joueur.

7. **minor — seuils non fixés dans des AC.** s02 AC7 « la limite retenue à l'architecture », s04 AC4
   et s06 AC5 « la tolérance fixée en recherche », s12 AC4 « trop longue », s14 AC6 « la taille
   retenue », s16 AC4 « la règle de semaine fixée au plan ». Chacune est testable **une fois la
   valeur fixée** ; nommer explicitement où elle est fixée et interdire une invention au plan, sinon
   le test sera gelé sur une valeur arbitraire.

8. **minor — s04 AC4 et s06 AC5, l'oracle Warcraft Logs.** L'en-tête du document impose des extraits
   courts à noms fictifs, jamais de log réel commité ; et le PRD exclut tout usage de l'API Warcraft
   Logs autre que la comparaison aux meilleurs. La provenance des valeurs de référence n'est pas
   réconciliée avec ces deux règles. Préciser que la référence est une comparaison **manuelle,
   figée dans le fixture**, pas un appel à l'API pendant le test.

9. **minor — s21-delete-my-account, complexité.** Notée 2, sous-évaluée : la story casse en cascade
   les données de sept stories, résilie chez le prestataire de paiement (AC5) et coupe l'accès MCP
   (AC6). Avec `Flow threshold: 2`, elle part sur la piste courte ; 3 serait plus juste (la règle
   d'escalade en vol la rattraperait, mais autant la scorer bien).

10. **minor — s17 AC1.** Aucune AC ne porte la mention du PRD « l'abonnement à l'assistant IA
    lui-même n'est pas compris », qui est une promesse de clarté commerciale, pas un détail de page.

11. **minor — s15 AC2.** La comparaison opt-in est restreinte à « classe et spécialisation égales »,
    ce que le PRD ne demande pas (« sur le même boss »). Restriction sensée et rattrapée par AC6,
    mais à confirmer comme interprétation volontaire.

12. **minor — s16 AC1 et AC3.** Formulées en « compte sans abonnement » alors que l'abonnement
    n'existe qu'en s17 : à la livraison de s16, la limite s'applique à tous les comptes. Le dire
    dans la story évite un test gelé sur un état impossible.

### Finding écarté — vérifié faux

Le reviewer a relevé en minor que `docs/prd.md` et `docs/stories.md` n'étaient pas commités, et
qu'aucune révision ne pouvait donc être citée. **Vérifié et faux** : `git ls-tree -r HEAD` les liste
tous les deux, `git log` donne `ec4daef` pour le PRD et `2235294` pour les stories, et
`git status --short` est vide. Les révisions sont citées en tête de ce rapport. Le finding est
écarté et ne compte pas dans la sévérité.

## Verdict

Le périmètre est couvert, aucune exclusion n'est réintroduite, les ids et l'ordre de dépendance sont
sains, et le 5 du PRD est correctement découpé — c'est un bon découpage.

Deux majors demandent une édition avant de dériver des stories : la **règle de visibilité des autres
joueurs d'un combat** (décision produit, finding 2) et l'**AC8 de s17** qui mélange gate de mise en
production et critère gelé (finding 1).

Max severity: major
Stories ready: no
