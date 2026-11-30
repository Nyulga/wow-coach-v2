# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` et `docs/stories.md` (24 stories) à HEAD `1adce8e`
(branche `dev`, « docs: s15 and s24 - tanks not supported for now (review majors) »). Revue du
2026-11-30, en contexte neuf, lecture seule, par le sous-agent `stories-reviewer`, sans lire les
revues précédentes. Revues antérieures : `c304072`, `0e53f7b`, `a36745d`, `891e204`, `a0c1502`.

- **Aucun intent** : pas de dossier `docs/intents/`, les 24 stories indiquent toutes
  `Source: docs/prd.md`, pas de tracker. Le seul mot « intent » du fichier est une remarque dans les
  notes de s18.
- **Aucune source ne manque.**

## Couverture du périmètre

| Fonction du PRD | Couverte par | OK ? |
|---|---|---|
| Comptes utilisateur : inscription, connexion | s01 | ✅ |
| Suppression de mon compte et de toutes mes données | s21 (+ s24 AC11 pour le webhook) | ✅ |
| Comptes administrateurs : gérer les utilisateurs et les logs | s12 (crée le rôle admin), s22 (utilisateurs), s23 (logs) | ✅ |
| Envoi et lecture du combat log (noté 5 au PRD, découpé) | s02 (envoi et liste), s04, s06, s07, s08 (lecture des chiffres) | ✅ (voir le major sur s02 AC7) |
| Compatibilité avec le patch : affichage et refus des formats non pris en charge | s02 AC8–AC9 (refus), s05 (patch affiché, réglable) | ✅ |
| Vue détaillée : dégâts, soins, buffs/debuffs, graphiques, familiers, absorptions, surplus | s04, s06, s07, s08, s09 | ✅ |
| Historique de mes logs et progression sur un même boss | s02 AC4, s10 | ✅ |
| Accès MCP : lire le résumé, renvoyer des conseils affichés et gardés | s11, s14 | ✅ |
| Doctrine de coaching : rédaction par l'admin, envoi à l'assistant | s12, s13 | ✅ |
| Comparaison avec les joueurs qui ont donné leur accord (opt-in) | s15 | ✅ |
| Comparaison aux meilleurs de ma spécialisation, pour abonnés, avec l'accès Warcraft Logs du joueur (site et assistant) | s19, s20 (AC6 pour l'assistant), s21 AC3 (suppression de l'accès) | ✅ |
| Abonnement à 5,99 € (illimité), 3 coachings par semaine sans abonnement, résiliation, paiement refusé | s16, s17, s18 | ✅ |
| Partage sur Discord sans bot, message clair si Discord ne répond pas | s24 | ✅ |

- [x] Chaque fonction de la table « In scope (core loop) » est livrée par au moins une story.
- [x] Intents : sans objet. La seule source est le PRD.

## Périmètre

- [x] Aucune exclusion du PRD n'est rouverte, vérifiées une par une :
  - **Classements** : s20 utilise les meilleurs joueurs uniquement pour la comparaison, ce que le
    PRD autorise ; aucun classement n'est affiché.
  - **Clé Warcraft Logs du site** : s19 l'interdit explicitement.
  - **Appels à l'API Warcraft Logs dans les tests** : s04 les interdit.
  - **Discord** : s24 utilise un webhook, sans bot ni liaison de compte.
  - **Pas de rôle coach ni de vue d'équipe** : s04 AC7 n'affiche que le contenu d'un log téléversé,
    ce que les contraintes du PRD autorisent.
  - **Doctrine** : s12 AC2 empêche un joueur de la modifier.
- [x] Aucune story ne sort du périmètre. s03 (choisir son personnage) n'est pas une ligne du PRD,
  mais elle est nécessaire à « mes chiffres » et à « ma progression ».

## Qualité des stories

- [x] Chaque story livre une tranche utilisable de bout en bout ; aucune couche technique.
- [~] Les critères peuvent presque tous devenir des tests. Exceptions mineures : s09 AC4 (« reste
  lisible ») et s03 AC4 (formulation vague).
- [x] Les notes agentiques sont présentes et utiles dans les 24 stories.
- [x] Chaque story a une note de complexité, aucune à 5. Les neuf stories à 4 (s02, s11, s12, s17,
  s18, s19, s20, s21, s24) disent toutes leur risque.

## La liste dans son ensemble

- [x] L'ordre des dépendances s'exécute de haut en bas : chaque dépendance déclarée pointe vers
  une story antérieure, sans boucle. Quelques dépendances ne sont pas déclarées (minor), mais
  visent toutes des stories antérieures.
- [x] Identifiants bien formés, uniques et stables (`s01-…` à `s24-…`).
- [x] Pas de chevauchement réel : s02 refuse et s05 affiche et rend réglable ; s17 et s18 se
  partagent proprement le cycle d'abonnement.

## Findings

- **major — s02-upload-log-list-fights (AC7 et note)** : le critère fixe le plancher à 1 Go et le
  présente comme la « taille des vrais logs annoncée au PRD ». Or le PRD parle de fichiers allant
  « de quelques centaines de Mo à **plus d'1 Go** ». Une architecture plafonnée à 1 Go respecterait
  AC7 tout en refusant de vrais logs de raid, cœur de la valeur. Le plancher et le test doivent
  dépasser 1 Go, ou le porteur doit fixer une taille réelle observée.
- **major — s22-admin-manage-users** : quand un admin désactive un compte abonné, aucun critère ne
  dit ce que devient son abonnement. Ce compte ne peut plus se connecter : il ne peut ni résilier
  (s18 exige d'être connecté) ni supprimer son compte (s21 aussi). Il resterait débité sans
  recours — le « pire des cas » que la note de s21 AC5 veut éviter — et ne pourrait plus exercer
  son droit RGPD à l'effacement.
- **minor — s02 AC1 (et s10 AC4, s15 AC2)** : « même difficulté » inclut le niveau de clé en
  Mythique+, mais aucun critère ne garantit que ce niveau est lu et enregistré pour un combat de
  donjon ; s02 AC1 dit seulement « la difficulté ».
- **minor — s04 AC7 et s06 AC7** : ces critères citent le « réglage d'opt-in », qui n'apparaît
  qu'en s15 ; cette partie n'est pas testable à la livraison de s04 et s06. Référence en avant dans
  la formulation, pas dans l'ordre ; s15 AC5 la reprend.
- **minor — s06 AC7** : « tous les soigneurs », alors que AC1 liste « les joueurs ».
- **minor — s21 (Dependencies)** : AC3 efface « mes personnages » (s03) et « mon compteur de
  coachings » (s16), non déclarées en dépendances. De même, s24 AC11 teste la suppression de
  compte sans déclarer s21. L'ordre reste exécutable.
- **minor — s21 face à s22 AC5** : s22 interdit à un admin de se désactiver lui-même, mais s21 lui
  permet de supprimer son propre compte, peut-être le dernier admin. Et l'auteur des versions de
  doctrine (s12 AC5) se heurte à s21 AC3 (« plus aucune donnée rattachée à mon compte »).
- **minor — s12 AC3 et s13 AC2** : « enregistrer » contre « publier » ; on ne sait pas si une
  version enregistrée devient active tout de suite, ni si l'admin peut réactiver une version
  précédente.
- **minor — s23 AC1** : « le boss concerné » au singulier, alors qu'un log contient plusieurs
  combats de boss (s02 AC1).
- **minor — s09 AC4** : « reste lisible » ne peut pas devenir un test ; seule la seconde moitié
  (l'intervalle s'adapte et il est affiché) le peut.
- **minor — s03 AC4** : changer de personnage vaut-il pour un seul log ou pour tout le compte ?
  « Les écrans qui s'appuient dessus » est vague.
- **minor — s16 AC1–AC2** : relire plusieurs fois le résumé du même combat compte-t-il comme
  plusieurs coachings ? Un assistant IA peut appeler l'outil plusieurs fois dans une seule
  conversation et épuiser le quota de 3. La règle doit être explicite.

## Verdict

Ni trou de couverture, ni sortie du périmètre, ni ordre impossible. Deux défauts major touchent
des critères d'acceptation : s02 AC7 (plancher à 1 Go) et s22 (abonné désactivé qui reste
débité). Ce sont deux corrections rapides du markdown, à faire avant `/ztp-plan`.

Le skill impose seulement qu'un critical donne « no » ; rien n'y dit qu'un major bloque. Ce « no »
est le jugement du relecteur. Les minors peuvent se corriger au fil de l'eau.

Max severity: major
Stories ready: no
