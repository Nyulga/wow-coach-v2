# PRD — Wow Coach V2
Source: docs/brief.md

## Idea validation
### Problem
Les joueurs de World of Warcraft (Retail) qui veulent progresser utilisent aujourd'hui Warcraft Logs,
qui montre en détail ce qui s'est passé pendant un combat. L'outil dit **ce qui s'est passé**, pas
**quoi faire pour progresser** : le joueur lit des tableaux de chiffres et doit en déduire seul ses
axes de travail. Il n'a aucun suivi de sa propre évolution d'une semaine à l'autre.
Ce que ça lui coûte aujourd'hui :
- du temps : à lire ses logs, des guides ou des vidéos sans savoir quoi changer ;
- des essais ratés : il répète des échecs sur un boss sans comprendre son erreur ;
- sa place en groupe : des performances faibles le font refuser en groupe ou en raid.

### Target users
Le joueur de WoW **Retail** qui veut progresser sur son personnage (DPS ou heal), en raid ou en
donjon Mythique+, et qui **utilise déjà un assistant IA** (Claude, ChatGPT…). Il ne sait pas
interpréter un combat log seul et accepte de téléverser ses logs pour se faire analyser. Le site le
guide pour brancher son assistant.

Le produit ne s'adresse ni à un coach, ni à un raid leader, ni à une guilde : seuls les rôles
**joueur** et **admin** existent.

Premier utilisateur réel : le porteur du projet en personne — joueur WoW Retail qui veut progresser
et utilise déjà un assistant IA.

### Hypothesis to verify
Un joueur (hors tank) qui a reçu un conseil de son assistant IA sur un essai améliore son chiffre
clé (DPS ou HPS) d'au moins 5 % sur un essai suivant du même boss et de la même difficulté, dans
les 30 jours.
Signal mesurable : parmi au moins 10 joueurs (hors tanks) ayant un conseil enregistré sur un premier
essai puis un second essai du même boss et de la même difficulté dans les 30 jours, au moins 70 %
améliorent leur chiffre clé d'au moins 5 %.
Les tanks sont exclus du signal : ils n'ont pas de chiffre clé comparable.
**Non vérifiée avant de construire.**

## Starting point
- Situation: new project
- Product type: web application

La V1 n'a jamais été développée : aucun code et aucune donnée à reprendre. Aucune maquette ni
spécification V1 exploitable n'a été fournie.

## Reference
- **Warcraft Logs** — site où l'on envoie son fichier de combat log pour voir en détail dégâts,
  soins, buffs et debuffs. On n'en reprend pas : les classements mondiaux (rankings / parses en
  percentiles), le replay visuel du combat, l'envoi en direct (live logging). Son API sert uniquement
  à comparer un combat aux meilleurs joueurs de la même spécialisation — via l'accès que le joueur
  renseigne lui-même.
- **WoWAnalyzer** — analyse automatique d'un log avec suggestions. On en reprend l'idée d'analyse ;
  ici le coaching passe par l'assistant IA du joueur, branché sur le site et nourri par la doctrine
  de coaching de la plateforme.

## Perimeter
### In scope (core loop)
La boucle de valeur : j'envoie mon log → je vois mes chiffres → mon assistant IA me conseille → je
refais le boss → je vois si j'ai progressé.

| Feature | Complexity (1-5) | Why this score |
|---|---|---|
| Comptes utilisateur : inscription, connexion | 2 | Formulaire et enregistrement classiques |
| Suppression de mon compte et de toutes mes données | 2 | Confirmation et suppression simples ; obligatoire (RGPD) |
| Comptes administrateurs : gérer les utilisateurs et les logs | 4 | Rôles et droits distincts ; gardé pour protéger un site public |
| Envoi et lecture du fichier combat log officiel de WoW Retail | 5 | Format externe, fichiers très volumineux ; gardé bien que 5 car c'est la base de toute la valeur |
| Compatibilité avec le patch : le site affiche le patch du jeu avec lequel ses chiffres sont compatibles, et refuse clairement un log dont le format n'est pas pris en charge plutôt que d'afficher des chiffres faux | 2 | Lecture de la version du log et message clair ; protège la confiance dans les chiffres |
| Vue détaillée d'un combat : dégâts, soins, buffs/debuffs, graphiques | 4 | Nombreux types d'événements, rattachement des familiers à leur joueur, absorptions et surplus de soin, graphiques dans le temps |
| Historique de mes logs et progression sur un même boss | 2 | Liste et comparaison simples ; nécessaire pour mesurer l'hypothèse |
| Accès MCP pour l'assistant IA du joueur : il lit le résumé de ses combats, renvoie des conseils concrets, que le site affiche et garde dans l'historique | 4 | Intégration externe (serveur MCP) avec connexion par compte ; c'est le cœur de la valeur |
| Doctrine de coaching servie par la plateforme : en plus du résumé, l'assistant reçoit les consignes d'analyse définies sur le site, pour que ses conseils suivent notre méthode ; un administrateur les rédige et les met à jour | 3 | Contenu versionné côté site, servi à l'assistant, édition réservée à l'admin |
| Comparaison avec d'autres utilisateurs du site sur le même boss, uniquement entre joueurs qui ont donné leur accord (opt-in) | 3 | Logique de comparaison entre joueurs et réglage d'accord par joueur |
| Comparaison de mon combat aux meilleurs joueurs de ma spécialisation sur le même boss, réservée aux abonnés, via l'accès à l'API Warcraft Logs que le joueur renseigne lui-même (affichée sur le site et lisible par l'assistant IA) | 4 | Accès tiers fourni et conservé par joueur : donnée sensible, jamais affichée en clair, supprimée avec le compte ; vérification que l'accès fonctionne et message clair s'il est invalide ou révoqué |
| Abonnement : 5,99 € par mois pour un coaching IA illimité ; sans abonnement, 3 coachings par semaine (un coaching = l'assistant IA lit le résumé d'un combat ; lister ses combats reste gratuit et illimité). L'abonnement à l'assistant IA lui-même n'est pas compris | 4 | Paiement par carte via un prestataire externe, abonnement récurrent (résiliation, paiement refusé), limite hebdomadaire à compter |
| Partage sur Discord : depuis la page d'un combat, publier dans un salon Discord choisi son chiffre clé, sa progression et le dernier conseil de l'assistant IA | 3 | Envoi d'un message vers Discord, sans bot ; règle de ce qui est partagé et message clair si Discord ne répond pas |

Scale: 1 trivial CRUD · 2 form + persistence + list · 3 business logic / several states · 4 integrations, payments, roles · 5 real-time, migrations, external systems. A 5 is an out-of-scope candidate — keep it only if it IS the core value.

### Out of scope
- Classements mondiaux (rankings / parses en percentiles)
- Replay visuel du combat (carte animée des positions)
- Envoi des logs en direct pendant le raid (live logging)
- **Clé d'accès à l'API Warcraft Logs fournie par le site** : chaque abonné apporte la sienne
- Tout autre usage de l'API Warcraft Logs que la comparaison aux meilleurs joueurs de sa
  spécialisation (import de rapports, classements, etc.)
- Versions du jeu autres que Retail (Classic, etc.)
- Autres offres payantes : plusieurs niveaux d'abonnement, paiement à l'unité, autres moyens de
  paiement que la carte
- IA payée ou hébergée par le site : l'analyse est faite par l'assistant IA du joueur
- Application mobile (iOS / Android)
- Bot Discord (commandes dans Discord, liaison d'un compte Discord) et partage vers d'autres
  plateformes que Discord
- Gestion de guilde (roster, inscriptions aux raids, gestion d'équipe)
- **Rôle coach** : aucun compte coach, aucun accès aux logs d'un autre joueur au titre d'un rôle de
  coach. Les seuls rôles sont joueur et admin
- **Vue d'équipe / raid leader** : aucun écran qui agrège les joueurs d'un raid ou d'une guilde
- **Édition de la doctrine de coaching par un joueur** : seul l'admin la rédige

### Differentiation
Au lieu de tableaux de chiffres, l'assistant IA du joueur — branché sur le site et nourri par la
doctrine de coaching de la plateforme — dit en langage simple quoi changer au prochain essai, et
l'historique montre si ça a marché. Ce n'est pas un rapport, c'est une trajectoire.

## Constraints
**Budget et moyens**
- Budget très serré : hébergement et stockage gratuits ou presque. Aucun coût d'IA supporté par le
  site : l'analyse est faite par l'assistant IA du joueur.
- Construit seul, par un non-développeur avec un agent : la technique doit rester simple à maintenir.

**Technique**
- Volume : les combat logs réels pèsent de quelques centaines de Mo à plus d'1 Go. L'envoi, le
  stockage et la lecture sont le cœur technique du produit, pas un détail d'implémentation.
- Justesse à chaque patch : les chiffres doivent rester justes après chaque patch du jeu (le format
  du log et les règles de calcul peuvent changer d'une semaine à l'autre). Chaque patch demande une
  vérification et, si besoin, une mise à jour rapide ; en attendant, un format non pris en charge est
  refusé plutôt que mal analysé.

**Réglementaire**
- RGPD : comptes avec e-mail d'utilisateurs européens — données personnelles protégées, droit de
  suppression du compte.
- **Ce que couvre l'accord explicite (opt-in), et ce qu'il ne couvre pas.** L'opt-in gouverne la
  **comparaison entre joueurs du site** : sans lui, les chiffres d'un joueur ne sont jamais repris
  dans la comparaison proposée à un autre joueur, et il n'est pas possible de rechercher ou de
  consulter ses combats. Il est retirable à tout moment.
  Il ne gouverne **pas** le contenu d'un log qu'un joueur a lui-même téléversé : un combat log de
  raid contient par nature les 20 participants, et la page d'un combat les affiche tous, nommés,
  comme le fait la référence du PRD. Un joueur inscrit sur le site et présent dans le log d'un autre
  y apparaît donc nommé, qu'il ait donné son accord ou non.
- Statut légal : encaisser de l'argent demande un statut (par exemple une micro-entreprise), **pas
  encore en place** à la rédaction de ce PRD. L'abonnement n'est pas ouvert au public avant qu'il
  existe ; le développement et les tests du paiement peuvent se faire avant.

**Dépendances**
- API Warcraft Logs : le site n'a **pas** de clé propre. Chaque abonné renseigne son propre accès et
  consomme son propre quota. Le site conserve cet accès sans jamais l'afficher en clair et le
  supprime avec le compte. La forme exacte de l'accès côté Warcraft Logs, ses limites d'appels et ce
  que ses conditions d'utilisation disent d'un usage par un tiers sont **à vérifier en recherche**
  avant la story concernée, et non supposés ici.
- Paiement : par carte, via Stripe. Le site ne stocke jamais de données de carte bancaire : Stripe
  les garde.
- Budget du paiement : les frais de Stripe sont prélevés sur chaque abonnement — estimés à environ
  0,38 € sur 5,99 € (carte européenne standard 1,5 % + 0,25 €, plus 0,7 % Stripe Billing pour
  l'abonnement). Chiffre relevé le 2026-11-27 lors du cadrage d'un projet antérieur, **non revérifié
  à la rédaction de ce PRD** : à confirmer sur stripe.com/fr avant d'ouvrir l'abonnement.
- Discord : le partage dépend du service Discord ; s'il ne répond pas, un message clair s'affiche et
  le reste du site fonctionne normalement.

## Success criteria
- Tout le périmètre « In scope » est livré et fonctionne en production.
- Signal de l'hypothèse : au moins 10 joueurs (hors tanks) ont un conseil enregistré sur un premier
  essai puis un second essai du même boss et de la même difficulté dans les 30 jours, et au moins
  70 % d'entre eux améliorent leur chiffre clé (DPS ou HPS) d'au moins 5 %.
- Testeurs recrutés dans la guilde du porteur du projet et sur des serveurs Discord WoW.
