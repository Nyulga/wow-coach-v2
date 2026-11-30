# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` et `docs/stories.md` (24 stories) à HEAD `0e53f7b`
(branche `dev`, « docs: blind complexity check - align 9 story notes with the scale »), avec la
checklist `templates/stories-review-checklist.md`. Revue du 2026-11-30, en contexte neuf, lecture
seule, par le sous-agent `stories-reviewer`. Revue antérieure : `c304072`.

- **Intents :** aucun. Il n'y a pas de dossier `docs/intents/`, et les 24 stories ont toutes
  `Source: docs/prd.md` : le périmètre approuvé est le PRD seul.
- **Aucune source ne manque.**
- **Ancienne revue :** lue seulement après l'analyse, pour comparer ; ce n'est pas une source de
  périmètre. Plusieurs notes ont changé depuis (s04 et s06 de 4 à 3, s10, s22 et s23 de 2 à 3,
  s12, s19, s21 et s24 de 3 à 4).

## Couverture du périmètre

| Fonction du PRD (In scope, 13 lignes) | Couverte par | OK ? |
|---|---|---|
| Comptes : inscription, connexion | s01 | ✅ |
| Suppression de mon compte et de toutes mes données | s21, s24 AC11 | ⚠️ couverte, mais les critères ne garantissent pas l'effacement du compte lui-même (M2) |
| Admin : gérer les utilisateurs et les logs | s12 (rôle), s22, s23 | ✅ |
| Envoi et lecture du combat log (noté 5) | s02, puis s04 et s06 | ⚠️ le 5 est bien découpé, mais aucun critère ne garantit qu'on accepte la taille réelle des logs (M3) |
| Compatibilité patch : affichage et refus | s02 AC8/AC9 (refus), s05 (affichage et réglage) | ✅ |
| Vue détaillée : dégâts, soins, buffs/debuffs, graphiques | s04, s06, s07, s08, s09 | ✅ |
| Historique de mes logs et progression sur un boss | s02 AC4/AC5, s10 | ✅ |
| Accès MCP : lecture du résumé, conseils affichés et gardés | s11, s14 | ✅ |
| Doctrine rédigée par l'admin et servie à l'assistant | s12, s13 | ✅ |
| Comparaison entre joueurs du site, avec accord (opt-in) | s15 | ✅ |
| Comparaison aux meilleurs de ma spé (abonnés, accès du joueur, lisible par l'IA) | s19, s20 | ⚠️ le cas « accès révoqué » repose sur un critère de s19 intestable à sa livraison (M1) |
| Abonnement 5,99 €, sinon 3 coachings par semaine | s16, s17, s18 | ✅ |
| Partage Discord : chiffre clé, progression, dernier conseil | s24 | ✅ |

- [x] Chaque fonction « In scope » est livrée par au moins une story. Les trois réserves ⚠️ sont
  des défauts de critères (major), pas des trous de couverture.
- [x] Intents : sans objet.

## Périmètre

- [x] Aucune exclusion du PRD n'est réintroduite, vérifiées une par une :
  - pas de classement ni de percentile : s20 affiche un écart en %, pas un rang ;
  - pas de replay, pas d'envoi en direct, rien d'autre que Retail : s02 refuse les autres formats ;
  - pas de clé Warcraft Logs fournie par le site : la note de s19 l'interdit ;
  - aucun autre usage de l'API : note de s20 ; les tests de s04 n'appellent pas l'API ;
  - une seule offre, paiement par carte via le prestataire, aucune IA payée par le site ;
  - pas de bot Discord ni de liaison de compte : s24 n'utilise qu'un webhook sortant ;
  - pas de rôle coach, pas de vue d'équipe : s04 AC7 respecte la contrainte RGPD du PRD ;
  - doctrine modifiable par l'admin seulement : s12 AC2.
- [x] Aucune story ne dépasse le périmètre. Le filtre par rôle de s15 est une interprétation du
  PRD, pas un ajout.

## Qualité des stories

- [x] Chaque story apporte une valeur de bout en bout ; aucune couche technique.
- [ ] Chaque critère peut devenir un test : **non** (M1, M3, et les minors m5, m6).
- [x] Les notes pour l'agent sont présentes et utiles dans les 24 stories.
- [x] Chaque story a une complexité, aucune n'est notée 5. Les neuf stories notées 4 (s02, s11,
  s12, s17, s18, s19, s20, s21, s24) énoncent toutes leur risque.

## La liste dans son ensemble

- [ ] Ordre des dépendances : pas de cycle, toutes les dépendances déclarées pointent vers des
  stories antérieures, **mais une référence en avant dans s19** (M1) et une plus légère dans s03 (m7).
- [x] Identifiants s01 à s24 bien formés (`s<number>-<slug>`), uniques, sans trou.
- [ ] Pas de chevauchement : léger chevauchement de test entre s05 AC4 et s02 AC8 (m4).

## Findings

**M1 — major — s19-my-warcraftlogs-access — critères qui dépendent d'une story plus tardive.**
- AC4 (« la comparaison aux meilleurs redevient indisponible et le dit ») et AC6 (« un accès
  révoqué produit un message clair à la prochaine utilisation ») décrivent le comportement de la
  comparaison, qui n'existe qu'à s20, livrée après.
- À la livraison de s19, l'accès ne sert qu'à la vérification d'AC1 : ces deux critères sont
  intestables, ou poussent l'agent à construire une partie de s20 en avance.
- s20 ne reprend pas le cas « accès révoqué » : son AC3 couvre l'absence d'accès, son AC4
  l'indisponibilité de Warcraft Logs et le quota épuisé. L'exigence du PRD (« message clair s'il
  est invalide ou révoqué ») ne tient donc qu'à un critère intestable.
- Correction : limiter s19 AC4 à ce que s19 livre (l'accès est supprimé, la page indique qu'aucun
  accès n'est enregistré) et déplacer le cas « révoqué » dans s20.

**M2 — major — s21-delete-my-account — l'effacement du compte lui-même n'est exigé par aucun critère.**
- AC2 demande seulement que la connexion soit refusée : une simple désactivation (celle de s22)
  le satisfait.
- AC3 liste logs, combats, conseils, personnages, accès Warcraft Logs et réglage d'accord, mais
  ni l'e-mail ni le compte, alors que la note de s01 dit que l'e-mail est une donnée personnelle.
- Il ne cite pas non plus le compteur de coachings (s16) ni les traces d'abonnement côté site
  (s17, s18).
- Une suppression « douce » qui garde l'e-mail passerait tous les tests, contrairement à la
  promesse du PRD (« toutes mes données », RGPD).

**M3 — major — s02-upload-log-list-fights AC7 — « taille représentative » n'est pas défini.**
- Le PRD dit que les logs réels pèsent de quelques centaines de Mo à plus d'1 Go, et que c'est le
  cœur technique du produit.
- AC7 renvoie la limite à l'architecture sans fixer de plancher : une architecture qui retiendrait
  100 Mo ferait passer AC7, alors que la plupart des vrais logs seraient refusés.
- Correction : relier ce critère à la taille annoncée par le PRD, ou dire explicitement que
  l'architecture doit la couvrir.

**m1 — minor — s03, s10, s15, s20 — rien ne dit où se fixe le lien spécialisation → rôle (DPS,
soigneur, tank).** Le chiffre clé, le cas tank (s10 AC5, s20 AC7) et la comparaison par rôle (s15)
en dépendent ; s03 AC3 n'enregistre que classe et spécialisation. Donnée du jeu qui change avec
les patchs : nommer l'étape qui la fixe (la recherche, par exemple).

**m2 — minor — s15-compare-with-opt-in — pas de critère pour un tank.** s10 et s20 traitent ce
cas, s15 non ; AC7 (« aucun joueur comparable ») donnerait la mauvaise raison à un tank.

**m3 — minor — s02 — le niveau de clé Mythique+ n'est cité nulle part comme donnée à lire dans le
log**, alors que la définition de « même difficulté » et s10 AC4 en dépendent.

**m4 — minor — s05 AC4 vérifie de nouveau la règle de refus de s02** (« … et ce que refuse s02 ») :
deux tests pour la même règle. Limiter AC4 à l'affichage.

**m5 — minor — s09 AC4 et s24 AC7 — « reste lisible » est un jugement, pas un test.** Garder la
partie mesurable : pour s09, l'intervalle d'échantillonnage s'adapte et est indiqué ; pour s24, le
message est tronqué sous la limite de Discord.

**m6 — minor — s20 AC1 — « les meilleurs joueurs » n'est pas défini** : ni leur nombre, ni le calcul
de la référence (moyenne, médiane, meilleur). À trancher en recherche pour un test reproductible.

**m7 — minor — s03 AC4 — « les écrans qui s'appuient dessus » n'existent pas encore à la livraison
de s03** (ils arrivent avec s04 AC5 et s10). Limiter le critère à ce que s03 livre : le personnage
proposé par défaut change.

**m8 — minor — s21 — un administrateur peut supprimer son propre compte et laisser le site sans
aucun admin.** s22 AC5 ne protège que contre la désactivation de soi-même.

### Remarques, non comptées dans la sévérité

- s16 compte un coaching à chaque lecture de résumé, comme le définit l'en-tête du document : un
  assistant qui relit deux fois le même combat consomme deux coachings. À confirmer par le
  porteur, ce n'est pas un défaut.
- s11 AC4 (« résumé de mon personnage ») ne dit pas quoi faire pour un combat où aucun personnage
  n'a été choisi ; s03 AC5 ne couvre que le site.
- s17 AC11 est fermé par défaut : s19 et s20 resteront inaccessibles en production tant que
  l'abonnement ne sera pas ouvert au public. C'est voulu par le PRD (statut juridique), mais le
  critère de succès « tout fonctionne en production » en dépend.

## Verdict

Ce qui va bien : le périmètre est entièrement couvert sur le fond, aucune exclusion n'est
réintroduite, le 5 du PRD est bien découpé et l'ordre des dépendances déclarées est exécutable de
haut en bas.

Les trois majors sont des défauts réels de critères, qui se corrigent en quelques lignes de
markdown mais passeraient sinon dans la recherche, le plan et les tests :
- s19 contient des critères intestables à sa livraison, et le cas « accès révoqué » n'est
  rattaché à aucun critère testable ;
- s21 permet une suppression qui garde l'e-mail ;
- s02 ne garantit pas qu'on accepte la taille des vrais logs.

Aucun finding n'est critical ; le « no » est le jugement du relecteur, qui recommande de corriger
les trois majors avant la recherche. Les minors peuvent attendre.

Max severity: major
Stories ready: no
