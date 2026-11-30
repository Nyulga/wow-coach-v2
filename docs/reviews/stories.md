# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` et `docs/stories.md` (24 stories) à HEAD `891e204`
(branche `dev`, « docs: s10 compares only same character and same spec (review major) »), avec la
grille `templates/stories-review-checklist.md`. Revue du 2026-11-30, en contexte neuf, lecture
seule, par le sous-agent `stories-reviewer`, sans lire les revues précédentes. Revues
antérieures : `c304072`, `0e53f7b`, `a36745d`.

- **Intents :** aucun. Il n'y a pas de dossier `docs/intents/` ni de tracker, et toutes les
  stories ont pour Source `docs/prd.md`.
- **Aucune source ne manque.**

## Couverture du périmètre

| Fonction du PRD | Couverte par | OK ? |
|---|---|---|
| Comptes : inscription, connexion | s01 | ✅ |
| Suppression de mon compte et de toutes mes données | s21 (et s24 AC11 pour le webhook) | ✅ |
| Comptes admin : gérer utilisateurs et logs | s12 (rôle), s22, s23 | ✅ |
| Envoi et lecture du combat log officiel | s02 (envoi et liste), s04 et s06 (lecture des chiffres) | ✅ |
| Compatibilité patch : affichage et refus d'un format non pris en charge | s02 AC8-AC9 (refus), s05 (affichage du patch, configuration) | ✅ |
| Vue détaillée : dégâts, soins, buffs/debuffs, graphiques (familiers, absorptions, surplus) | s04, s06, s07, s08, s09 | ✅ |
| Historique de mes logs et progression sur un même boss | s02 AC4, s10 | ✅ |
| Accès MCP : lecture du résumé, conseils renvoyés, affichés, gardés | s11, s14 | ✅ |
| Doctrine de coaching servie, rédigée par l'admin | s12, s13 | ✅ |
| Comparaison opt-in entre joueurs du site | s15 | ✅ |
| Comparaison aux meilleurs de sa spé via l'accès WCL du joueur (abonnés, jamais en clair, supprimé avec le compte, accès invalide ou révoqué, lisible par l'assistant) | s19, s20, s21 AC3 | ✅ |
| Abonnement 5,99 €, 3 coachings gratuits par semaine, résiliation, paiement refusé | s16, s17, s18 | ✅ |
| Partage Discord (chiffre clé, progression, dernier conseil, sans bot, Discord qui ne répond pas) | s24 | ✅ |

- [x] Chaque fonction du tableau « In scope (core loop) » est livrée par au moins une story.
- [x] Intents : sans objet.

## Périmètre

- [x] Aucune exclusion du PRD n'est modifiée, et aucun intent n'est nécessaire.
- [x] Aucune story ne sort du périmètre : pas de classement ni de percentile ; pas de bot ni de
  liaison de compte Discord ; pas de clé WCL fournie par le site ; pas de rôle coach ni de vue
  d'équipe ; doctrine modifiable par l'admin seulement ; pas d'IA payée par le site. La présence
  nominative des joueurs d'un log est conforme à la contrainte RGPD du PRD (s04 AC7, s06 AC7,
  s15 AC5).

## Qualité des stories

- [x] Chaque story est une tranche livrable de bout en bout ; aucune couche technique. s03 et s05
  sont petites mais ont un effet visible pour l'utilisateur.
- [ ] Chaque critère d'acceptation peut devenir un test : deux exceptions majeures, s15 AC2 et la
  contradiction s19 AC4/AC5.
- [x] Les notes agentiques sont présentes et utiles.
- [x] La complexité est notée, aucun 5 non découpé, et chaque 4 énonce son risque (s02, s11, s12,
  s17, s18, s19, s20, s21, s24).

## La liste dans son ensemble

- [x] L'ordre des dépendances est exécutable : aucun cycle, chaque dépendance pointe vers une
  story de numéro inférieur. Les mentions de stories ultérieures dans les notes (s02 vers s05, s03
  vers s20, s09 vers s11, s19 vers s21) sont informatives.
- [x] Les ids sont au format `sNN-slug`, uniques et stables.
- [x] Pas de chevauchement réel : les découpages s02/s05, s16/s17, s17/s18 et s19/s20 sont
  explicites et cohérents.

## Constats

### Majeurs

- **s19-my-warcraftlogs-access — AC4 contredit AC5.**
  - AC4 dit « Je peux retirer mon accès » ; AC5 dit « Un compte sans abonnement n'accède pas à
    cette page ».
  - Un ancien abonné (résiliation ou échec de renouvellement, s18 AC3/AC4) garde donc son accès
    WCL, qui est un secret, sans pouvoir le retirer autrement qu'en supprimant son compte.
  - À trancher : soit le retrait reste possible sans abonnement, soit l'accès est effacé quand
    l'abonnement prend fin.
- **s15-compare-with-opt-in — AC2 n'est pas reproductible.**
  - AC2 dit « mon chiffre clé face à ceux des joueurs… ». AC4 fixe la règle pour les autres
    joueurs (leur meilleur chiffre), mais pas pour moi quand j'ai plusieurs essais sur ce boss et
    cette difficulté : le combat ouvert, mon meilleur, ou le dernier ?
  - Un test ne peut pas fixer la valeur attendue — l'ambiguïté que la note de cette story dit
    vouloir éviter.

### Mineurs

- **s02** : notée 4 alors que la notation à l'aveugle donnait 5 et que le PRD note la fonction 5
  pour « fichiers très volumineux ». Justification et risque écrits, découpage s02/s04/s06
  réel : au porteur de valider ce choix en connaissance de cause.
- **s02** : aucun critère ne vérifie la lecture du niveau de clé d'un Mythique+ (AC1 dit seulement
  « difficulté »), alors que s10 AC4, s15 et s20 reposent sur « même difficulté = même niveau de
  clé ».
- **s06** : AC3 parle d'un « soin absorbé par un bouclier ». En jeu, « soin absorbé » désigne un
  soin bloqué par un effet négatif ; il s'agit ici des dégâts absorbés par un bouclier, comptés
  comme soin du poseur. La note le précise, pas le critère.
- **s06** : AC7 dit « tous les soigneurs », AC1 « les joueurs ». À harmoniser.
- **s12** : AC3 parle d'« enregistrer » une nouvelle version, s13 AC2 de la « publier » ; on ne
  sait pas si enregistrer rend la version active.
- **s15** : le cas d'un personnage tank n'est pas prévu, alors que s10 AC5 et s20 AC7 le traitent.
- **s15** : AC8 (« ne révèle que le chiffre clé et le personnage ») est à rapprocher d'AC2 (classe
  et spécialisation affichées) : préciser qu'elles font partie du « personnage ».
- **s16** : relire le résumé du même combat compte-t-il comme un nouveau coaching ? Règle produit à
  fixer par le porteur ; elle change le résultat attendu d'AC1.
- **s17** : dans AC5, « ne débite pas deux fois » est hors du contrôle du site ; mieux vaut « ne
  crée qu'un seul abonnement ni n'en change l'état ».
- **s20** : « les meilleurs joueurs » n'est pas défini (combien, quelle valeur de référence pour
  l'écart d'AC2). À fixer en recherche, mais à rendre explicite dans le critère.
- **s21** : dépendances manquantes s03 (personnages), s16 (compteur) et s18 (données
  d'abonnement), effacées par AC3 ; la note « traverse sept stories » est inexacte. L'ordre reste
  correct.
- **s22** : un compte désactivé reste-t-il visible dans les comparaisons opt-in (s15) ?
- **s24** : « l'adresse du webhook n'est jamais réaffichée en entier » figure seulement dans les
  notes, alors que s19 fait d'un secret équivalent un critère (AC3).
- **s01** : la règle du « mot de passe conforme » (AC1, AC3) n'est fixée nulle part.

## Verdict

Aucun manque de couverture, aucune fuite hors périmètre, et l'ordre des dépendances est sain. Deux
défauts majeurs (s19 et s15) sont à corriger avant la suite ; ce sont deux petites retouches de
texte dans `docs/stories.md`. Les mineurs peuvent être traités en même temps ou en recherche.

Max severity: major
Stories ready: no
