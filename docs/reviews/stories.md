# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` et `docs/stories.md` à HEAD `c304072` (branche `dev`, arbre
propre, poussé sur `origin/dev`). Revue du 2026-11-30, en contexte neuf, lecture seule.
Revues antérieures : `2235294`, puis `04f028f`.
`Intent source: repo` et `docs/intents/` inexistant : aucun intent lié, les 24 stories portent
`Source: docs/prd.md`. Périmètre approuvé = le PRD seul. Aucune source manquante ou inaccessible.

## Perimeter coverage

| PRD feature (In scope, 13 lignes) | Covered by | OK ? |
|---|---|---|
| Comptes utilisateur : inscription, connexion | s01 (AC1-AC6) | ✅ |
| Suppression de mon compte et de toutes mes données | s21 (AC1-AC7) + s24 AC11 | ✅ |
| Comptes administrateurs : gérer les utilisateurs **et les logs** | s12 (rôle + frontière), s22 (AC1-AC5), s23 (AC1 liste, AC2 recherche, AC3-AC6 retrait) | ✅ la moitié « voir les logs » est désormais délivrée |
| Envoi et lecture du combat log officiel (noté 5 au PRD) | s02 (4) puis s04, s06, s07, s08, s09 | ✅ le 5 est éclaté, aucune story ne reste à 5 |
| Compatibilité avec le patch : affichage **et** refus | s05 AC1 (le **patch du jeu**), AC2-AC5 ; refus en s02 AC8/AC9 | ✅ les deux moitiés sont couvertes |
| Vue détaillée d'un combat : dégâts, soins, buffs/debuffs, graphiques | s04, s06, s07, s08, s09 | ✅ |
| Historique de mes logs et progression sur un même boss | s02 AC4/AC5, s10 | ✅ |
| Accès MCP : lit le résumé, renvoie des conseils, affichés et gardés | s11 (AC3, AC4), s14 (AC1, AC2, AC5) | ✅ |
| Doctrine servie par la plateforme, rédigée par l'admin | s12, s13 | ✅ |
| Comparaison entre utilisateurs du site, opt-in | s15 | ✅ |
| Comparaison aux meilleurs de ma spé, abonnés, accès du joueur, lisible par l'IA | s19, s20 (AC1, AC6) | ✅ |
| Abonnement 5,99 €/mois illimité ; 3 coachings/semaine sinon ; lister reste gratuit ; IA du joueur non comprise | s16 (AC1, AC2), s17 (AC1, AC2, AC6, AC7), s18 | ✅ |
| Partage sur Discord : chiffre clé, progression, dernier conseil | s24 (AC3) | ✅ |

- [x] Every feature of the PRD "In scope (core loop)" table is delivered by at least one story —
  **les deux trous de couverture de la revue précédente sont réellement comblés** : s05 AC1 affiche
  maintenant le patch du jeu (et AC2 la version de format, distinguée explicitement en note), et
  s23 AC1/AC2 donnent à l'admin la vue et la recherche des logs avant le retrait.
- [x] Every linked intent accepted and covered — sans objet, aucun intent.

## Scope

- [x] Any change to a PRD exclusion has an explicit approved intent decision — aucune exclusion
  touchée, revérifiées une par une : aucun classement ni percentile (s20 le limite à la comparaison
  autorisée), pas de replay, pas de live logging, aucune clé API côté site (s19 l'interdit
  nommément), aucun autre usage de l'API, aucune version hors Retail (s02 AC2/AC8 refusent), un
  seul palier et carte via prestataire (s17 AC10), aucune IA payée par le site (note s11), pas
  d'app mobile, **pas de bot Discord ni de liaison de compte** (s24 : webhook sortant seul), pas de
  gestion de guilde, pas de rôle coach (s15 AC5 interdit de rechercher ou consulter les combats
  d'un non-opt-in), doctrine réservée à l'admin (s12 AC2).
- [x] No story goes beyond the perimeter — « vue d'équipe / raid leader » réexaminée contre s04 AC1,
  s06 AC1 et s23 AC1 : la table des joueurs d'un **combat** est autorisée par la contrainte RGPD du
  PRD, et la liste admin des logs relève de la ligne « gérer les logs ». s03 n'est pas une ligne du
  tableau mais le prérequis de « mon chiffre clé / ma progression » : admissible.
- Le déplacement du refus de version de s05 vers s02 AC8/AC9 **ne crée pas de doublon de
  périmètre** : s02 refuse, s05 affiche et rend modifiable. La frontière est écrite des deux côtés
  (note s02, note s05) et les deux notes concordent.

## Story quality

- [x] Each story is an end-to-end shippable slice — aucune story « base de données », « parseur » ou
  « couche API » : le parseur naît dans s02, le rôle admin dans s12, le serveur MCP dans s11, le
  compteur dans s16, le webhook dans s24.
- [x] Every acceptance criterion can become a test — tous les seuils renvoyés hors story nomment
  désormais leur phase (s02 AC7 architecture, s04 AC4 et s06 AC5 recherche, s12 AC4 et s14 AC6
  recherche) et s16 AC4 fixe la règle de semaine dans la story (lundi 00:00 UTC). Restent deux
  clauses subjectives et une classification non établie (findings 1, 4).
- [x] Agentic notes présentes et utiles dans les 24 stories — pièges nommés (`SPELL_SUMMON`,
  `SPELL_ABSORBED`, recouvrement d'aura, quota concurrent, webhook forgé, conseil non fiable, 2 000
  caractères Discord). La provenance de l'oracle de s04 AC4 et s06 AC5 est maintenant écrite noir
  sur blanc — relevé manuel figé en fixture, aucun appel à l'API en test : le minor correspondant
  est clos.
- [x] Complexity scored ; aucun 5 ; les sept 4 (s02, s04, s06, s11, s17, s18, s20) énoncent chacun
  leur risque. s21 est passée à 3 avec justification. Reste s23 (finding 2).

## The list as a whole

- [x] Dependency order executable — les 24 listes de dépendances ne pointent que vers des numéros
  inférieurs, aucun cycle. s05 ne dépend plus de s04 : plus de fenêtre où des chiffres s'affichent
  sans contrôle de version, puisque le refus est en s02. Les listes complétées (s18 → s16,
  s22 → s11/s12/s17, s23 → s02/s10/s12/s14/s15) sont exactes. **Toutes les références croisées ont
  été revérifiées après renumérotation et sont justes** : s05 AC3 → s02 AC8, s06 AC7 et s15 AC5 →
  s04 AC7, s14 AC5 → s10, note s16 → s17 AC6/AC7, note s18 → s17 **AC11** (l'obsolescence
  précédente est corrigée), s24 AC11 → s21, note s21 « sept stories » = 7 dépendances.
- [x] Ids well-formed, unique, stable — s01 à s24, format `s<number>-<slug>`, aucun doublon, aucun
  trou.
- [x] No overlap — s04/s06/s07/s08/s09 découpent la page de combat en tranches visibles distinctes ;
  s16 (compteur) et s17 (levée) sont explicitement complémentaires ; s12 (rôle) / s22 / s23
  réutilisent la même frontière. Seul point de friction : s05 AC4, qui assertionne le comportement
  de s02 (finding 3).

## Findings

1. **minor — la classification DPS / heal / tank n'est établie par aucune AC.** s10 AC5 (« un
   personnage tank affiche ses essais sans chiffre clé »), s15 AC2/AC3 (« le même rôle que moi »),
   s20 AC7 et la définition même de « chiffre clé » reposent tous sur une correspondance
   spécialisation → rôle. Or s03 AC3 n'enregistre que « sa classe et sa spécialisation, lues dans
   le log » : aucune story ne dit où cette correspondance est fixée, alors qu'elle est de la donnée
   de jeu qui bouge avec les patchs — exactement le cas traité avec soin pour la version de format
   (notes s02 et s05). Nommer la phase qui la fixe, comme ailleurs.

2. **minor — s23-admin-delete-log, complexité 2.** AC4 efface en cascade les combats, chiffres et
   conseils rattachés, et AC5 **recalcule la progression** du joueur. Sur l'échelle du PRD,
   « business logic / several states » c'est 3, pas « form + persistence + list ». La story déclare
   cinq dépendances et détruit la donnée de quatre autres stories ; avec `Flow threshold: 2`, un 2
   l'envoie sur la piste courte. C'est le raisonnement qui a fait passer s21 de 2 à 3, appliqué à la
   seule story destructrice restante.

3. **minor — s05 AC4 assertionne le comportement de s02.** « Changer la version prise en charge dans
   la configuration change ce qu'affichent AC1 et AC2, **et ce que refuse s02**, sans modification
   du code. » La note de s02 dit déjà que « la liste des versions prises en charge est de la
   configuration » : la modifiabilité existe donc dès s02, et « s05 la rend visible et modifiable »
   surestime ce que s05 ajoute. Conséquence concrète : le test gelé de s05 AC4 rejoue la règle de
   refus de s02 AC8. Nommer la source de vérité unique — la configuration posée en s02 — et borner
   AC4 à l'affichage, pour que deux tests gelés ne couvrent pas la même règle.

4. **minor — deux critères s'appuient sur « reste lisible », qui ne devient pas un test.** s09 AC4
   (« le graphique reste lisible sur un combat court comme sur un combat long ») et s24 AC7 (« le
   message publié reste lisible »). Dans les deux cas la partie testable est à côté : l'intervalle
   d'échantillonnage s'adapte et est indiqué ; le message est tronqué sous la limite Discord. Garder
   la clause mesurable et reléguer « lisible » au motif, sinon le test gelé portera sur un jugement.

5. **minor — s15, aucun critère pour un tank.** s10 AC5 et s20 AC7 traitent explicitement le cas
   « ce personnage n'a pas de chiffre clé » ; s15 compare des chiffres clés et ne le fait pas. AC7
   (« aucun joueur comparable ») dirait la mauvaise chose à un tank : le problème n'est pas l'absence
   d'adversaire mais l'absence de chiffre comparable. Une AC de plus, cohérente avec les deux autres
   stories de comparaison.

6. **minor — le niveau de clé Mythique+ n'est jamais nommé comme donnée à lire.** La définition en
   tête du document fait du niveau de clé la « difficulté » d'un M+, et s10 AC4 en dépend pour ne
   jamais comparer un +8 à un +12. La story qui enregistre la difficulté est s02 (AC1), dont ni l'AC
   ni les notes ne mentionnent cette extraction — là où les autres pièges de parsing sont nommés
   événement par événement. Un oubli ici casse s10 AC4 sans qu'aucun test de s02 ne rougisse.

### Observations, non comptées dans la sévérité

- La note de s21 plaide 4 (« toucher une intégration et un paiement relève de 4 ») et inscrit 3.
  Effet pratique nul — avec `Flow threshold: 2`, 3 comme 4 prennent la piste complète — et le risque
  est énoncé.
- La note de s15 revendique le filtrage par rôle comme « interprétation volontaire, validée par le
  porteur ». Cette validation n'est pas vérifiable en contexte neuf, mais l'interprétation tient sur
  le PRD lui-même : son « chiffre clé (DPS ou HPS) » rend une comparaison inter-rôles vide de sens,
  et AC3 rend la spécialisation disponible. Le minor 9 de la revue précédente est traité.
- s17 AC11 fermé par défaut laisse s19 et s20 inatteignables en production jusqu'à l'ouverture de
  l'abonnement. C'est la contrainte de statut juridique du PRD, pas un défaut du découpage — mais le
  critère de succès « tout le périmètre fonctionne en production » en dépend.
- s17 AC5 « ne débite pas deux fois » décrit un effet côté prestataire ; ce que le site peut prouver
  est l'idempotence de son traitement. Formulation, pas défaut.
- s07 et s08 étendent la vue « tous les joueurs » au détail des sorts et des auras sans redire la
  frontière de s04 AC7. Les AC restent cadrées « sur un combat » : pas de fuite, mais un rappel
  protégerait d'une jointure inter-logs au plan.

## Verdict

Les deux majors de la revue précédente sont **réellement clos**, et pas seulement touchés : s05 AC1
promet bien le patch du jeu, avec la note qui explique pourquoi patch et version de format sont deux
choses ; s23 AC1/AC2 rendent le retrait atteignable et délivrent la moitié « voir les logs » de la
ligne PRD. Le déplacement du refus en s02 AC8/AC9 est, en plus, un meilleur découpage que celui
demandé : aucun chiffre ne peut s'afficher avant le contrôle de version, et il supprime le minor
d'ordonnancement sur s05. Les dix minors ont été traités, et les références croisées survivent à la
renumérotation.

Les 13 lignes du périmètre sont couvertes, aucune exclusion n'est réintroduite, le 5 du PRD reste
proprement éclaté, l'ordre est exécutable de haut en bas. Ce qui reste est de la finition : une
classification de rôle sans phase assignée, un score à 3 pour s23, un chevauchement de test entre
s05 AC4 et s02 AC8, deux « lisible » à muscler, un cas tank manquant en s15 et le niveau de clé M+ à
nommer. Rien qui empêche de dériver les stories.

Max severity: minor
Stories ready: yes
