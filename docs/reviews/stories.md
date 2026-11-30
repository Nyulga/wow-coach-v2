# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` et `docs/stories.md` à HEAD `04f028f` (branche `dev`,
`git status --short` vide). Revue du 2026-11-30, en contexte neuf, lecture seule.
Revue antérieure : même fichier, stories à `2235294`.
Aucun intent lié : `Intent source: repo`, `docs/intents/` inexistant ; les 24 stories portent
`Source: docs/prd.md`. Périmètre approuvé = le PRD seul.

## Perimeter coverage

| PRD feature (In scope) | Covered by | OK ? |
|---|---|---|
| Comptes utilisateur : inscription, connexion | s01-sign-up-sign-in | ✅ |
| Suppression de mon compte et de toutes mes données | s21-delete-my-account (+ s24 AC11) | ✅ |
| Comptes administrateurs : gérer les utilisateurs **et les logs** | s12 (rôle + frontière d'autorisation), s22-admin-manage-users, s23-admin-delete-log | ⚠️ users ✅ ; côté logs, aucune AC ne donne la vue ou la recherche (finding 2) |
| Envoi et lecture du combat log officiel (noté 5 au PRD) | s02 (4) + s04, s06, s07, s08, s09 | ✅ le 5 est découpé, aucune story ne reste à 5 |
| Compatibilité avec le patch | s05-patch-compatibility | ⚠️ le refus ✅ ; **l'affichage du patch du jeu n'est délivré par aucune AC** (finding 1) |
| Vue détaillée d'un combat : dégâts, soins, buffs/debuffs, graphiques | s04, s06, s07, s08, s09 | ✅ |
| Historique de mes logs et progression sur un même boss | s02 AC4/AC5, s10-boss-progress-history | ✅ |
| Accès MCP : résumé lu, conseils renvoyés, affichés et gardés | s11-connect-ai-assistant, s14-ai-advice-on-fight | ✅ |
| Doctrine de coaching servie, rédigée par l'admin | s12-admin-write-doctrine, s13-serve-doctrine-to-assistant | ✅ |
| Comparaison entre utilisateurs du site, opt-in | s15-compare-with-opt-in | ✅ — restriction classe+spé non demandée (finding 9) |
| Comparaison aux meilleurs de ma spé, abonnés, accès du joueur, lisible par l'IA | s19-my-warcraftlogs-access, s20-compare-with-top-players (AC6) | ✅ |
| Abonnement 5,99 €/mois illimité ; 3 coachings/semaine sinon ; IA du joueur non comprise | s16, s17 (AC1, AC2, AC6, AC7), s18 | ✅ |
| Partage sur Discord (chiffre clé, progression, dernier conseil) | s24-share-fight-discord (AC3) | ✅ |

- [ ] Every feature of the PRD "In scope (core loop)" table is delivered by at least one story —
  **deux lignes seulement partiellement délivrées** : le patch affiché et la vue admin des logs
- [x] Every linked intent accepted and covered — sans objet : aucun intent, donc aucune source
  inaccessible

## Scope

- [x] Any change to a PRD exclusion has an explicit approved intent decision — **aucune exclusion
  touchée**, vérifiées une par une : pas de classement ni de percentile (s20 se limite à la
  comparaison autorisée, note explicite), pas de replay, pas de live logging, aucune clé API côté
  site (s19 l'interdit nommément), aucun autre usage de l'API, aucune version hors Retail, un seul
  niveau d'abonnement et carte via prestataire (s17 AC10), aucune IA payée par le site (note s11),
  pas d'app mobile, pas de bot Discord ni de liaison de compte (s24 : webhook sortant seul), pas de
  gestion de guilde, pas de rôle coach, doctrine réservée à l'admin (s12 AC2).
- [x] No story goes beyond the perimeter — l'exclusion « vue d'équipe / raid leader » a été examinée
  contre s04 AC1 et s06 AC1 (tableau de tous les joueurs d'un combat) : le PRD l'autorise
  désormais explicitement dans sa contrainte RGPD, et l'exclusion vise un écran qui **agrège un
  raid ou une guilde**, pas la table d'un combat. Pas de fuite. `s03-choose-my-character` n'est pas
  une ligne du tableau mais le prérequis de « mon chiffre clé / ma progression » : admissible.

**Les deux majors de la revue précédente sont traités, et correctement.** s17 AC11 est devenu un
réglage **testable dans ses deux états** — plus de jalon de production gelé dans un critère, plus de
« comptes explicitement autorisés » hors des rôles joueur et admin. Et la frontière de l'opt-in est
tranchée au PRD puis portée par s04 AC7, s06 AC7 et s15 AC4, qui se citent l'une l'autre sans se
contredire.

## Story quality

- [x] Each story is an end-to-end shippable slice — aucune story « base de données », « parseur » ou
  « couche API » : le parseur naît dans s02, le rôle admin dans s12, le serveur MCP dans s11, le
  compteur dans s16
- [ ] Every acceptance criterion can become a test — plusieurs seuils renvoyés ailleurs et un oracle
  non réconcilié (findings 4, 5)
- [x] Agentic notes présentes et utiles dans les 24 stories — pièges nommés (`SPELL_SUMMON`,
  `SPELL_ABSORBED`, recouvrement d'aura, quota concurrent, webhook forgé, conseil non fiable)
- [x] Complexity scored ; aucun 5 ; les sept 4 (s02, s04, s06, s11, s17, s18, s20) énoncent chacun
  leur risque — s21 reste sous-évaluée (finding 8)

## The list as a whole

- [x] Dependency order executable — toute dépendance déclarée pointe vers un numéro inférieur, aucun
  cycle, aucune AC ne suppose une story ultérieure (s14 AC5 → s10, s15 AC4 → s04, s24 AC11 → s21 :
  tous antérieurs). Une référence croisée est devenue fausse après édition (finding 7)
- [x] Ids well-formed, unique, stable — s01 à s24, format `s<number>-<slug>`, aucun doublon
- [x] No overlap — s04/s06/s07/s08/s09 découpent la page de combat en tranches visibles distinctes ;
  s16 (compteur) et s17 (levée), s12 (rôle) et s22 (réutilisation) sont complémentaires

## Findings

1. **major — s05-patch-compatibility, AC1.** Le PRD promet « le site **affiche le patch du jeu** avec
   lequel ses chiffres sont compatibles ». AC1 n'affiche que « la version du format de combat log
   qu'il prend en charge » (`COMBAT_LOG_VERSION`). Ce ne sont pas la même information : un joueur
   sait quel patch il joue, pas quelle version de format son client écrit. Aucune autre story
   n'affiche le patch. La moitié « refus clair » de la ligne est bien couverte (AC2, AC3) ; la moitié
   « affichage » ne l'est pas, et le test gelé d'AC1 figera la mauvaise information. Non classé
   critical parce que la ligne du tableau a bien sa story et qu'une AC suffit à combler le trou.

2. **major — s23-admin-delete-log, couverture.** Le PRD demande à l'admin de « gérer les utilisateurs
   **et les logs** ». s22 donne la liste des comptes, leur état et la frontière d'autorisation ; s23
   démarre au retrait : **aucune AC ne donne à l'admin la vue, la liste ou la recherche des logs**.
   AC1 (« un administrateur retire un log ») suppose un point d'entrée qu'aucun critère n'exige, donc
   la tranche n'est pas exécutable de bout en bout telle qu'elle est spécifiée, et la moitié « voir
   les logs » de la ligne PRD reste non délivrée.

3. **minor — s05, placement dans l'ordre.** s05 dépend de s02 **et** de s04 : entre la mise en
   production de s04 et celle de s05, des chiffres s'affichent sans contrôle de version, ce que la
   contrainte « refuser plutôt que mal analyser » veut précisément empêcher. La note l'assume
   (« l'écart doit rester court »), mais rien ne le garantit. Placer s05 avant s04, ou porter le
   refus de version dans s02.

4. **minor — seuils renvoyés hors de la story.** s02 AC7 « la limite retenue à l'architecture »,
   s04 AC4 et s06 AC5 « la tolérance fixée en recherche », s12 AC4 « trop longue pour être servie »,
   s14 AC6 « la taille retenue », s16 AC4 « la règle de semaine fixée au plan ». Chacune devient
   testable **une fois la valeur fixée** ; seules s04 et s19 interdisent explicitement de l'inventer
   au plan. Nommer la phase qui fixe chaque valeur, sinon un test sera gelé sur un nombre arbitraire.

5. **minor — s04 AC4 et s06 AC5, provenance de l'oracle.** L'en-tête du document interdit de
   committer un log réel et impose « de courts extraits avec des noms fictifs » ; le PRD interdit
   tout usage de l'API Warcraft Logs autre que la comparaison aux meilleurs. Or ces deux AC comparent
   à « ceux de Warcraft Logs pour le même combat ». La seule voie compatible — extraire un combat
   réel complet, renommer les personnages, figer les totaux relevés à la main dans la fixture —
   n'est écrite nulle part. Ce sont les deux AC qui fondent la confiance dans tout le produit : la
   décision mérite d'être inscrite en recherche avant s04.

6. **minor — s18, s22, s23 : listes de dépendances incomplètes.** s18 AC3 suppose le compteur (s16,
   atteint seulement par transitivité via s17) ; s22 AC1 suppose l'état d'abonnement (s17) et AC2 les
   appels d'assistant (s11) ; s23 AC1 suppose les comparaisons (s15), AC2 les conseils (s14), AC3 la
   progression (s10). L'ordre reste exécutable, mais les listes doivent le dire : elles sont ce que
   lira `/ztp-research`.

7. **minor — s18, note agentique obsolète.** « Une fois cette story livrée, la restriction d'**AC8**
   de s17 est levée » : depuis l'édition, l'AC8 de s17 est « un paiement refusé ou abandonné laisse
   le compte sans abonnement », et le réglage d'ouverture est l'AC11. La note pointe le mauvais
   critère et laisse croire que s18 doit contredire une AC gelée, ce que s17 AC11 prend justement
   soin d'exclure.

8. **minor — s21-delete-my-account, complexité 2.** La story efface en cascade les données de sept
   stories, résilie chez le prestataire de paiement (AC5) et coupe l'accès MCP (AC6) — selon
   l'échelle du PRD, « intégrations, paiements » relève de 4, et 3 serait un plancher honnête. Avec
   `Flow threshold: 2`, un 2 l'envoie sur la piste courte pour un manquement RGPD potentiel.

9. **minor — s15 AC2.** La comparaison opt-in est restreinte à « classe et spécialisation égales »,
   là où le PRD dit seulement « sur le même boss ». La restriction est sensée, mais elle réduit une
   promesse et rend la fonction quasi vide au lancement (AC6 devient l'état normal) : à confirmer
   comme interprétation volontaire.

10. **minor — s16, formulée sur un état qui n'existe pas encore.** AC1 et AC3 parlent d'un « compte
    sans abonnement » alors que l'abonnement naît en s17 : à la livraison de s16, la limite
    s'applique à tous les comptes. Le dire dans la story évite un test gelé sur une distinction
    inexistante.

### Observations, non comptées dans la sévérité

- s07 et s08 étendent la vue « tous les joueurs » au détail des sorts et des auras sans redire la
  frontière de s04 AC7. Les AC restent cadrées « sur un combat », mais un rappel protégerait contre
  une jointure inter-logs au plan.
- s17 AC11 fermé par défaut rend s19 et s20 inatteignables en production jusqu'à l'ouverture de
  l'abonnement. C'est la contrainte de statut juridique du PRD, pas un défaut du découpage — mais le
  critère de succès « tout le périmètre fonctionne en production » en dépend.

## Verdict

Bon découpage : périmètre couvert à deux AC près, aucune exclusion réintroduite, ids et ordre de
dépendance sains, le 5 du PRD proprement éclaté, et **les deux majors précédents réellement
résolus** — le réglage d'ouverture de s17 et la frontière de l'opt-in.

Il reste deux trous de couverture d'une ligne chacun — l'affichage du patch du jeu (s05) et la vue
admin des logs (s23) — à combler avant d'en dériver des stories.

Max severity: major
Stories ready: no
