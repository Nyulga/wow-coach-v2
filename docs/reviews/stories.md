# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` et `docs/stories.md` (24 stories) à HEAD `a0c1502`
(branche `dev`, « docs: review majors - s19 removal without subscription, s15 compares the open
fight »), avec la grille `templates/stories-review-checklist.md`. Revue du 2026-11-30, en contexte
neuf, lecture seule, par le sous-agent `stories-reviewer`, sans lire les revues précédentes.
Revues antérieures : `c304072`, `0e53f7b`, `a36745d`, `891e204`.

- **Intents :** aucun. Pas de dossier `docs/intents/`, pas de tracker, et toutes les stories ont
  pour source `docs/prd.md`. Le périmètre approuvé est le PRD seul.
- **Aucune source ne manque.**

## Couverture du périmètre

| Fonction du PRD | Couverte par | OK ? |
|---|---|---|
| Comptes : inscription, connexion | s01 | ✅ |
| Suppression de mon compte et de toutes mes données | s21 (+ s24 AC11 pour le webhook) | ✅ |
| Admin : gérer les utilisateurs et les logs | s12 (crée le rôle admin), s22, s23 | ✅ |
| Envoi et lecture du combat log Retail | s02, s04, s06, s07, s08 | ✅ |
| Compatibilité avec le patch (affichage + refus clair) | s02 AC8/AC9, s05 | ✅ |
| Vue détaillée : dégâts, soins, buffs/debuffs, graphiques, familiers, absorptions, surplus | s04, s06, s07, s08, s09 | ✅ |
| Historique de mes logs et progression sur un boss | s02 AC4, s10 | ✅ |
| Accès MCP : lecture du résumé, conseils affichés et gardés | s11, s14 | ✅ |
| Doctrine de coaching (rédaction admin, servie à l'assistant, versionnée) | s12, s13 | ✅ |
| Comparaison entre joueurs du site, avec accord (opt-in) | s15 | ✅ |
| Comparaison aux meilleurs de ma spécialisation (abonnés, accès Warcraft Logs du joueur, vérifié, jamais affiché, supprimé avec le compte, message si invalide) | s19, s20, s21 AC3 | ✅ |
| Abonnement 5,99 € et limite de 3 coachings par semaine (résiliation, paiement refusé) | s16, s17, s18 | ✅ |
| Partage sur Discord (sans bot, message clair si Discord ne répond pas) | s24 | ✅ |

- [x] Chaque fonction du tableau « In scope (core loop) » est livrée par au moins une story.
- [x] Intents : sans objet. Le signal de l'hypothèse se mesure hors produit, rendu possible par
  s10 + s14 AC5.

## Hors périmètre

- [x] Aucune exclusion du PRD n'est modifiée, donc aucun intent n'est nécessaire.
- [x] Aucune story ne sort du périmètre : s20 n'affiche ni classement ni percentile ; s24 se limite
  à un webhook (pas de bot, pas de liaison de compte Discord) ; s04 AC7 respecte la règle d'opt-in
  du PRD ; s12 réserve la doctrine à l'admin ; s19 interdit une clé fournie par le site ; s17 AC11
  respecte la contrainte de statut juridique.

## Qualité des stories

- [x] Chaque story livre une tranche utile de bout en bout ; aucune couche technique. Le rôle admin
  est créé à l'intérieur de s12. s12 et s19 ont peu de valeur seules, mais restent livrables et
  testables.
- [ ] Chaque critère d'acceptation peut devenir un test. Exceptions : s20 AC1/AC2, s15 et s24 pour
  les tanks.
- [x] Notes agentiques présentes et utiles dans les 24 stories.
- [x] Complexité notée sur chaque story, aucune note 5 ; le 5 du PRD est découpé en s02, s04 et s06.
  Les neuf stories notées 4 (s02, s11, s12, s17, s18, s19, s20, s21, s24) expliquent leur risque.

## La liste dans son ensemble

- [x] L'ordre des dépendances s'exécute de haut en bas : aucune ne pointe vers une story plus loin,
  aucune boucle. Les mentions de stories ultérieures dans les notes sont des renvois. Seule
  réserve : un renvoi dans un critère (mineur s04/s06).
- [x] Identifiants bien formés (`s<nombre>-<slug>`), uniques, de s01 à s24 sans trou.
- [x] Pas de chevauchement réel : s02 AC8/AC9 et s05 (refus et affichage), s16 et s17 (limite et
  levée), s21 et s24 AC11 (effacement du webhook) se partagent volontairement le travail.

## Constats

- **majeur — s20** : AC1 parle des « meilleurs joueurs » sans dire combien, ni quelle valeur sert
  de référence (le premier ? une moyenne des N premiers ?). AC2 affiche un écart en % sans dire par
  rapport à quoi. Ces deux critères ne peuvent pas devenir un test déterministe, et la story ne dit
  pas que ce point est « fixé en recherche ».
- **majeur — s15** : le cas du tank n'est pas défini. AC2 compare le « chiffre clé » au sein du
  « même rôle », alors qu'un tank n'a pas de chiffre clé. s10 AC5 et s20 AC7 traitent ce cas, s15
  non : un agent pourrait inventer une comparaison des tanks sur le DPS.
- **majeur — s24** : même trou pour le tank. AC3 publie « mon chiffre clé » et « l'écart en % », qui
  n'existent pas pour un tank, et aucun critère ne dit ce qui est publié dans ce cas.
- **mineur — s12 / s13** : on ne sait pas quand une version de doctrine devient active. s12 AC3 ne
  dit pas si la nouvelle version devient active automatiquement ; s13 AC2 parle de « publier », mot
  absent de s12.
- **mineur — s04 AC7 / s06 AC7** : ces critères parlent du « réglage d'opt-in », qui n'existe qu'à
  partir de s15 ; cette partie n'est pas testable à la livraison de s04 et s06. Sans danger, s15 AC5
  reprenant la règle.
- **mineur — s03 AC4** : « les écrans qui s'appuient dessus reflètent le nouveau choix » est vague ;
  à la livraison de s03, aucun écran ne s'appuie encore sur le personnage. Nommer l'effet
  vérifiable.
- **mineur — s15 AC8** : « ne révèle que le chiffre clé et le personnage » contredit à la lettre AC2
  (classe et spécialisation affichées). À reformuler.
- **mineur — s16 AC5** : « ne crée aucun conseil » ne correspond à rien : l'appel décompté est la
  lecture du résumé, pas l'enregistrement d'un conseil (s14).
- **mineur — s21** : effacer « mes personnages » ne doit pas toucher aux logs d'autres joueurs où
  mon personnage apparaît nommé (règle du PRD) ; rien n'empêche le dernier administrateur de
  supprimer son propre compte.
- **mineur — s22** : la désactivation d'un compte abonné ne dit pas ce qu'il advient du
  prélèvement ; un compte désactivé pourrait continuer d'être débité.
- **mineur — s23** : AC1 parle du « boss concerné » au singulier, alors qu'un log contient
  plusieurs combats de boss ; AC3 ne dit pas que le log retiré disparaît aussi des outils MCP (s11).

## Verdict

Aucun problème critique : tout le périmètre du PRD est couvert, rien ne sort du périmètre et
l'ordre des dépendances fonctionne. Les trois points majeurs (s20, s15, s24) sont des critères à
préciser avant de planifier ces stories ; ils ne bloquent pas le reste.

Max severity: major
Stories ready: yes
