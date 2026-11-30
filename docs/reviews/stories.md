# Stories Review — Wow Coach V2

**Sources reviewed** — `docs/prd.md` et `docs/stories.md` (24 stories, s01 à s24, toutes avec
`Source: docs/prd.md`) à HEAD `cc4ff08` (branche `dev`, « docs: review fixes - 3 GB floor,
deactivation cancels subscription, recurring minors »). Le relecteur, sans shell, n'a pas pu
vérifier la révision ; l'appelant l'a vérifiée : `git rev-parse --short HEAD` → `cc4ff08`, et
`git status --short docs/prd.md docs/stories.md` est vide (aucune modification non commitée).
Revue du 2026-11-30, en contexte neuf, lecture seule, par le sous-agent `stories-reviewer`, sans
lire les revues précédentes. Revues antérieures : `c304072`, `0e53f7b`, `a36745d`, `891e204`,
`a0c1502`, `1adce8e`.

- **Intents :** aucun. Pas de dossier `docs/intents/`, pas de tracker. Le périmètre approuvé est le
  PRD seul.
- **Aucune source ne manque.**

## Couverture du périmètre

| Fonction du PRD | Couverte par | OK ? |
|---|---|---|
| Comptes utilisateur : inscription, connexion | s01 | ✅ |
| Suppression de mon compte et de toutes mes données (RGPD) | s21 (et s22 AC7 si le compte est désactivé ; s24 AC11 pour le webhook) | ✅ |
| Comptes administrateurs : gérer les utilisateurs et les logs | s12 (crée le rôle admin), s22 (utilisateurs), s23 (logs : liste, filtre, retrait) | ✅ |
| Envoi et lecture du combat log officiel Retail | s02 (envoi, liste des combats), s04 et s06 (lecture des chiffres) | ✅ |
| Compatibilité avec le patch : patch affiché, refus clair d'un format non pris en charge | s02 AC8 et AC9 (refus), s05 (patch affiché, message nommant le patch, configuration) | ✅ |
| Vue détaillée d'un combat : dégâts, soins, buffs/debuffs, graphiques (familiers, absorptions, surplus de soin) | s04, s06, s07, s08, s09 | ✅ |
| Historique de mes logs et progression sur un même boss | s02 AC4, s10 | ✅ |
| Accès MCP : l'assistant lit le résumé, renvoie des conseils, le site les affiche et les garde | s11, s14 | ✅ |
| Doctrine de coaching rédigée par l'admin et servie à l'assistant | s12, s13 | ✅ |
| Comparaison opt-in avec les autres utilisateurs du site | s15 (et s21 AC4, s22 AC2) | ✅ |
| Comparaison aux meilleurs de ma spécialisation, réservée aux abonnés, avec l'accès Warcraft Logs du joueur (site et assistant) | s19 (accès vérifié, jamais réaffiché, retirable), s20 (comparaison, AC6 pour l'assistant, AC8 pour un accès révoqué), s21 AC3 | ✅ |
| Abonnement 5,99 €/mois, 3 coachings gratuits par semaine, résiliation, paiement refusé | s16, s17, s18 | ✅ |
| Partage sur Discord (chiffre clé, progression, dernier conseil, sans bot, message clair si Discord ne répond pas) | s24 | ✅ |

- [x] Chaque fonction du tableau « In scope (core loop) » du PRD est livrée par au moins une story.
- [x] Intents : sans objet.

Contraintes transverses du PRD également couvertes :
- **Opt-in qui ne masque pas les noms dans un log** : s04 AC7, s06 AC7, s15 AC5.
- **Statut légal avant d'ouvrir l'abonnement** : s17 AC11, réglage fermé par défaut.
- **Aucune donnée de carte stockée** : s17 AC10.
- **Discord indisponible** : s24 AC8.
- **Mesure de l'hypothèse** : faite hors produit ; les données nécessaires existent (s02 AC1 garde le
  niveau de clé, s10 donne la progression, s14 AC5 marque les essais conseillés).

## Hors périmètre

- [x] Aucune exclusion du PRD n'est modifiée, donc aucun intent n'est nécessaire.
- [x] Aucune story ne dépasse le périmètre. Points contrôlés : usage de l'API Warcraft Logs limité à
  s20 (l'appel de vérification de s19 AC1 est prévu par le PRD ; s04 AC4 interdit tout appel à l'API
  pendant un test) ; aucune clé Warcraft Logs du site ; Discord sans bot ni liaison de compte ;
  seuls rôles joueur et admin ; doctrine éditable par l'admin seul (s12 AC2) ; aucune IA payée par le
  site (s11) ; une seule offre, sans paiement à l'unité.

## Qualité des stories

- [x] Chaque story livre de la valeur de bout en bout ; aucune couche technique. Le rôle admin naît
  dans s12, la première story qui en a besoin. s19 a peu de valeur seule, mais elle est testable de
  bout en bout, et la séparer de s20 est justifié par le risque.
- [x] Chaque critère d'acceptation peut devenir un test, avec quelques formulations un peu floues
  (mineurs).
- [x] Les notes agentiques sont présentes et utiles dans les 24 stories.
- [x] Toutes les stories ont une complexité ; aucun 5 resté entier (la fonction notée 5 au PRD est
  découpée en s02, s04 et s06). Chaque story notée 4 énonce son risque : s02, s11, s12, s17, s18,
  s19, s20, s21, s22 et s24.

## La liste dans son ensemble

- [x] L'ordre des dépendances s'exécute de haut en bas, sans cycle : chaque dépendance pointe vers
  une story de numéro inférieur. Les mentions de stories plus loin (s03 vers s20, s09 vers s11, s16
  vers s17, s17 vers s18, s21 vers s22) ne sont que des renvois d'information. s24 AC11 complète s21
  sans créer de dépendance vers l'avant.
- [x] Identifiants bien formés (`s<numéro>-<slug>`), uniques et courts, de s01 à s24 sans trou ni
  doublon.
- [x] Pas de vrai doublon entre stories ; un léger flou de frontière est signalé ci-dessous.

## Constats

1. **Mineur — s02 — complexité ramenée de 5 à 4, et seuil de 3 Go.** La notation à l'aveugle avait
   proposé 5 ; la note défend 4 et nomme le risque, la règle est respectée. Mais AC7 impose un
   plancher de 3 Go, au-dessus de la contrainte du PRD (« plus d'1 Go »), sous un budget très
   serré. À reconfirmer par le porteur : si `/ztp-architect` montre que 3 Go demande un circuit
   d'envoi et de traitement à part, il faudra redécouper s02.
2. **Mineur — s02 et s05 — frontière floue sur la configuration des versions.** La note de s02 dit
   déjà que la liste des versions prises en charge est de la configuration ; s05 AC4 promet de la
   rendre modifiable « sans modification du code ». Préciser ce que livre chaque story.
3. **Mineur — s15 AC9 et s24 AC12 — fonctions retirées aux tanks.** Le PRD ne retire pas
   explicitement aux tanks la comparaison entre joueurs ni le partage Discord (un tank pourrait au
   moins partager son dernier conseil). Cohérent avec les utilisateurs visés (« DPS ou heal ») et
   avec « pas de chiffre clé pour un tank », mais consigné seulement dans les stories (« pour le
   moment »). À confirmer par le porteur ou à inscrire dans le PRD.
4. **Mineur — décisions du porteur consignées seulement dans stories.md** : filtre par rôle (s15),
   moyenne des 10 meilleurs EU et NA (s20), plancher de 3 Go (s02), remise à zéro le lundi 00:00 UTC
   (s16). Précisions à l'intérieur du périmètre, pas des ajouts ; à reporter dans le PRD pour
   qu'elles survivent à une réécriture des stories.
5. **Mineur — s17 AC5 — moitié non testable.** « Ne débite pas deux fois » dépend du prestataire ;
   seul « ne crée qu'un seul abonnement » est testable ici.
6. **Mineur — s17 — moyen de paiement non verrouillé.** Le PRD exclut tout autre moyen que la carte,
   mais aucun critère ni note ne l'impose. Certains produits Stripe activent d'autres moyens par
   défaut (à vérifier en recherche, non affirmé). Un garde-fou dans les notes suffirait.
7. **Mineur — s16 et s20 AC6 — décompte d'un coaching ambigu.** L'assistant qui lit la comparaison
   aux meilleurs (s20 AC6) consomme-t-il un coaching ? Un compte administrateur est-il soumis à la
   limite ? La définition en tête de stories.md suggère que non dans les deux cas, sans l'écrire.
8. **Mineur — s24 AC11 et s22 AC7 — effacement du webhook quand l'admin supprime.** s24 AC11 ne vise
   que la suppression faite par le joueur ; s22 AC7 reprend l'effacement de s21, qui ne connaît pas
   encore le webhook. Préciser que l'effacement du webhook vaut aussi pour la suppression par
   l'admin.
9. **Mineur — formulations un peu floues**, testables mais à préciser : s05 AC1 (« à un endroit
   visible depuis l'envoi d'un log ») ; s09 AC4 (« l'intervalle s'adapte », sans règle) ; s07 AC3
   (« distingués », sans dire comment).

Aucun constat critique ni majeur : tout le périmètre est couvert, rien ne sort du PRD, l'ordre des
dépendances est exécutable, et aucun identifiant n'est en double ou mal formé.

## Verdict

Max severity: minor
Stories ready: yes
