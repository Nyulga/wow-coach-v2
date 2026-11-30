# User Stories — Wow Coach V2

> One story = one shippable slice, written to be executed by an agent.
> Id format: `s<number>-<short-slug>` — reused in every pipeline file and in the branch name.

Les stories sont numérotées dans leur ordre de dépendance, à une exception près : **s06
(soigneurs) est placée après s14**, par décision du porteur, pour que le lot initial ne prenne en
charge que les DPS. L'ordre du fichier reste l'ordre d'exécution : aucune story ne suppose un
travail placé après elle.

La mesure du signal de l'hypothèse (10 joueurs hors tank, 70 %, +5 %, 30 jours) se fait **hors
produit**, par une requête directe sur les données : aucune story ne l'affiche.

## Définitions valables pour toutes les stories

- **Chiffre clé** : le DPS pour un DPS, le HPS pour un soigneur. Les tanks n'en ont pas.
- **Soigneurs** : pris en charge à partir de s06. Avant elle, un soigneur voit ses dégâts, mais ni
  HPS, ni progression, ni coaching sur ses soins : un message dit que les soigneurs ne sont pas
  encore pris en charge.
- **Même difficulté** : pour un raid, le même mode (Normal, Héroïque, Mythique). Pour un donjon
  Mythique+, **le même niveau de clé**. Comparer un +8 à un +12 n'est pas comparer la même chose.
- **Un coaching** : la première lecture du résumé d'un combat par l'assistant IA dans une semaine
  donnée. Relire un combat déjà compté cette semaine n'en est pas un nouveau. Lister ses combats
  n'en est pas un.

## Pièges communs à toutes les stories qui lisent un log

- **Dépôt public** : un vrai combat log contient les noms de vrais personnages. Ne jamais committer
  un log réel ; les tests utilisent de courts extraits avec des noms fictifs.
- Le format du combat log change avec les patchs du jeu (ligne `COMBAT_LOG_VERSION` en tête de
  fichier) : la version supportée est à fixer en recherche, à partir des logs d'exemple du porteur.
- Les fichiers réels pèsent de quelques centaines de Mo à **plus d'1 Go**. Où se fait la lecture
  (navigateur ou serveur) est une **décision d'architecture** sous contrainte de budget très serré :
  aucune story ne la tranche seule.
- Référence : Warcraft Logs sert de comparaison pour valider la justesse des chiffres sur un même log.

---

## Story s01-sign-up-sign-in — Créer un compte et se connecter
Source: docs/prd.md

**As a** visiteur **I want** créer un compte et me connecter **so that** mes logs et mes conseils me soient rattachés.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — Une inscription avec un e-mail valide et un mot de passe conforme crée le compte et me connecte.
- [ ] AC2 — Une inscription avec un e-mail déjà utilisé est refusée avec un message clair et ne crée pas de second compte.
- [ ] AC3 — Une inscription avec un e-mail mal formé ou un mot de passe non conforme affiche l'erreur sur le champ fautif et ne crée rien.
- [ ] AC4 — Une connexion avec les bons identifiants ouvre la session ; avec un mauvais mot de passe, elle est refusée sans dire lequel des deux champs est faux.
- [ ] AC5 — Une page réservée aux comptes connectés redirige un visiteur non connecté vers la connexion.
- [ ] AC6 — La déconnexion ferme la session : la page réservée redevient inaccessible.

### Dependencies
—

### Agentic notes
- Première story du produit : elle pose la session et la notion de « joueur connecté » dont toutes les suivantes dépendent.
- Le mot de passe n'est jamais stocké en clair ni renvoyé par une réponse.
- RGPD : l'e-mail est une donnée personnelle. Pas d'e-mail dans les journaux d'erreur.

---

## Story s02-upload-log-list-fights — Envoyer un combat log et voir ses combats de boss
Source: docs/prd.md

**As a** joueur **I want** envoyer mon fichier de combat log officiel **so that** je voie les combats de boss qu'il contient et puisse en choisir un.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Envoyer un combat log valide l'enregistre et affiche la liste des combats de boss qu'il contient, avec pour chacun le nom du boss, la difficulté (et, pour un donjon Mythique+, **le niveau de clé**), le résultat (réussi ou non) et la durée.
- [ ] AC2 — Un fichier qui n'est pas un combat log WoW est refusé avec un message clair, et rien n'est enregistré.
- [ ] AC3 — La liste ne montre que les combats de boss : les combats contre des créatures ordinaires n'y figurent pas.
- [ ] AC4 — Mes logs envoyés apparaissent dans une liste à moi, avec leur date d'envoi.
- [ ] AC5 — Un log envoyé par un autre joueur n'apparaît pas dans ma liste, et son ouverture directe renvoie « introuvable ».
- [ ] AC6 — Pendant un envoi long, l'interface indique que le traitement est en cours plutôt que de paraître figée.
- [ ] AC7 — Un log généré de **3 Go** (noms fictifs) est traité jusqu'à la liste des combats sans échec ; la limite de taille retenue à l'architecture n'est jamais inférieure à 3 Go.
- [ ] AC8 — **Un log dont la version de format n'est pas prise en charge est refusé**, avec un message qui dit laquelle il apporte et laquelle est attendue ; aucun combat n'est enregistré.
- [ ] AC9 — Un log dont l'en-tête ne porte aucune version de format lisible est refusé de la même façon.

### Dependencies
s01-sign-up-sign-in

### Agentic notes
- **Risque (4)** : c'est la story qui porte le point dur du produit — taille des fichiers et budget. La fonction correspondante est notée 5 au PRD ; elle est découpée ici en « envoyer et lister les combats » (s02) puis « lire les chiffres d'un combat » (s04 et s06).
- **Notée 4 et non 5** : la notation à l'aveugle a proposé 5 à cause de la taille des fichiers (plus d'1 Go). Ce n'est pas un signal de l'échelle : lire un fichier n'appelle aucun système externe. Ce poids est un risque d'architecture, tranché à `/ztp-architect`.
- La limite de taille d'AC7 est fixée **à l'architecture**, pas inventée au plan : elle découle du choix de l'endroit où se fait la lecture. Elle a un plancher de **3 Go**, fixé par le porteur au-dessus de la contrainte « Volume » du PRD (« de quelques centaines de Mo à plus d'1 Go ») pour couvrir les plus gros logs de raid : une architecture qui ne tient pas 3 Go casse la boucle de valeur.
- AC7 utilise un gros log **généré** avec des noms fictifs. Une vérification manuelle complémentaire avec un vrai log du porteur, jamais committé, est conseillée.
- Le cloisonnement d'AC5 est une règle métier, pas un réglage : elle se teste.
- **AC8 et AC9 sont ici et pas plus loin à dessein** : le contrôle de version doit exister avant que le moindre chiffre s'affiche (s04). Refuser vaut mieux qu'analyser de travers — contrainte du PRD. La liste des versions prises en charge est de la configuration ; s05 la rend visible et modifiable.
- Référence : la page « rapport » de Warcraft Logs liste de la même façon les combats d'un log.

---

## Story s03-choose-my-character — Indiquer quel personnage est le mien
Source: docs/prd.md

**As a** joueur **I want** indiquer quel personnage du log est le mien **so that** mon historique, mes conseils et mes comparaisons portent sur moi.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — Sur un log envoyé, je choisis mon personnage parmi ceux qu'il contient ; le choix est enregistré sur mon compte.
- [ ] AC2 — Un personnage déjà choisi est proposé par défaut sur les logs suivants où il apparaît.
- [ ] AC3 — Le personnage retenu porte sa classe et sa spécialisation, lues dans le log.
- [ ] AC4 — Je peux changer le personnage choisi sur un log ; le nouveau choix est enregistré pour ce log et devient celui proposé par défaut sur les logs suivants (AC2).
- [ ] AC5 — Un log où mon personnage n'apparaît pas me le dit clairement plutôt que d'afficher un écran vide.

### Dependencies
s02-upload-log-list-fights

### Agentic notes
- La spécialisation conditionne la comparaison aux meilleurs (s20) : si le log ne permet pas de la déduire de façon fiable, le dire plutôt que de deviner.
- Un même joueur peut avoir plusieurs personnages. Le modèle ne doit pas supposer un seul.

---

## Story s04-fight-damage-by-player — Voir les dégâts de chaque joueur sur un combat
Source: docs/prd.md

**As a** joueur **I want** voir les dégâts et le DPS de chaque joueur sur un combat **so that** je sache où je me situe.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — La page d'un combat liste les joueurs présents avec leurs dégâts totaux et leur DPS, triés par dégâts décroissants.
- [ ] AC2 — Les dégâts d'un familier, d'une invocation ou d'un totem sont comptés dans ceux de son propriétaire, pas comme un acteur séparé.
- [ ] AC3 — Le DPS est calculé sur la durée du combat retenue, et cette durée est affichée.
- [ ] AC4 — Sur un extrait de log de référence, les dégâts totaux de chaque joueur correspondent à ceux de Warcraft Logs pour le même combat, à la tolérance fixée en recherche.
- [ ] AC5 — Mon personnage est mis en évidence dans la liste.
- [ ] AC6 — Un combat sans aucun événement de dégât affiche une liste vide explicite, pas une erreur.
- [ ] AC7 — **Tous les joueurs présents dans le combat sont affichés nommés, qu'ils soient inscrits sur le site ou non** : aucun réglage d'un joueur ne masque son nom dans le contenu d'un log téléversé (règle reprise par s15 AC5 pour l'opt-in).

### Dependencies
s02-upload-log-list-fights, s03-choose-my-character

### Agentic notes
- **Risque** : justesse des chiffres. C'est la story qui établit la confiance dans tout le produit ; un écart avec Warcraft Logs ruine la valeur du coaching.
- Rattachement des familiers via `SPELL_SUMMON` et le propriétaire indiqué dans les champs du « combat log avancé ».
- La tolérance d'AC4 est fixée **en recherche**, pas inventée au plan.
- **Provenance de la référence d'AC4 : une comparaison manuelle, figée.** Mode opératoire à arrêter en recherche : prendre un combat d'un log réel du porteur, le réduire à un extrait court, remplacer les noms de personnages par des noms fictifs, relever **à la main** les totaux que Warcraft Logs affiche pour ce combat, et inscrire ces totaux attendus dans la fixture. **Aucun appel à l'API Warcraft Logs pendant un test** : le PRD en réserve l'usage à la comparaison aux meilleurs (s20), et le log réel n'est jamais committé.

---

## Story s05-patch-compatibility — Savoir avec quel patch les chiffres sont justes
Source: docs/prd.md

**As a** joueur **I want** savoir avec quel patch du jeu les chiffres du site sont compatibles, et qu'un log non pris en charge soit refusé **so that** je puisse faire confiance aux chiffres affichés.

### Complexity
2

### Acceptance criteria
- [ ] AC1 — Le site affiche, à un endroit visible depuis l'envoi d'un log, **le patch du jeu** avec lequel ses chiffres sont compatibles.
- [ ] AC2 — Il indique aussi la version du format de combat log attendue pour ce patch, afin qu'un refus soit compréhensible.
- [ ] AC3 — Le message de refus d'un log non pris en charge (s02 AC8) nomme le patch attendu, et pas seulement la version de format.
- [ ] AC4 — Changer la version prise en charge dans la configuration change ce qu'affichent AC1 et AC2, et ce que refuse s02, **sans modification du code**.
- [ ] AC5 — Un log dont la version est prise en charge suit le parcours normal, sans avertissement.

### Dependencies
s02-upload-log-list-fights

### Agentic notes
- **AC1 ne se déduit pas du log.** Un combat log porte une version de format (`COMBAT_LOG_VERSION`), jamais le numéro de patch du jeu. La correspondance patch ↔ version de format est une donnée que **nous** tenons à jour ; elle se fixe **en recherche**, à partir des logs d'exemple du porteur, et ne s'invente pas au plan.
- Le patch et la version de format sont deux informations distinctes, et le PRD promet la première : un joueur sait quel patch il joue, pas quelle version son client écrit. AC2 donne la seconde pour rendre le refus lisible.
- Les deux valeurs sont de la configuration, pas des constantes enfouies : elles changent à chaque patch.
- **Le refus d'un log non pris en charge est livré par s02 (AC8, AC9), pas ici.** Cette story livre la moitié « affichage » de la ligne du PRD, et rend la version supportée modifiable (AC4). Ainsi aucun chiffre ne peut s'afficher sans contrôle de version, même entre deux mises en production.
- Elle ne dépend donc plus de s04 : elle peut être livrée avant ou après, sans fenêtre de chiffres non contrôlés.

---

## Story s07-player-spell-breakdown — Voir le détail des sorts d'un joueur
Source: docs/prd.md

**As a** joueur **I want** ouvrir un joueur sur un combat et voir ses sorts un par un **so that** je comprenne d'où viennent ses dégâts.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — Ouvrir un joueur depuis la liste affiche ses sorts avec, pour chacun, le nombre d'utilisations et le total de dégâts.
- [ ] AC2 — La somme des sorts d'un joueur égale son total affiché dans la liste du combat.
- [ ] AC3 — Les coups critiques sont distingués des coups normaux.
- [ ] AC4 — Un sort venant d'un familier du joueur apparaît dans son détail, identifié comme tel.
- [ ] AC5 — Un joueur sans aucun sort sur ce combat affiche un détail vide explicite.

### Dependencies
s04-fight-damage-by-player

### Agentic notes
- Les sorts de soin arrivent avec s06, placée après s14 : cette story ne traite que les dégâts.
- AC2 est le garde-fou : si le détail ne se raccorde pas au total, c'est le total ou le détail qui est faux.
- Référence : la vue « par sort » d'un joueur dans Warcraft Logs.

---

## Story s08-fight-buffs-debuffs — Voir les buffs et debuffs d'un joueur
Source: docs/prd.md

**As a** joueur **I want** voir les buffs reçus et les debuffs posés par un joueur avec leur temps de présence **so that** je repère un buff mal entretenu.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — Le détail d'un joueur liste les buffs qu'il a reçus pendant le combat, avec leur durée totale de présence et le pourcentage du combat couvert.
- [ ] AC2 — Il liste séparément les debuffs qu'il a posés, avec la même mesure.
- [ ] AC3 — Un buff appliqué plusieurs fois compte la somme de ses périodes, sans compter deux fois un recouvrement.
- [ ] AC4 — Un buff encore actif à la fin du combat est compté jusqu'à la fin du combat.
- [ ] AC5 — Un buff appliqué avant le début du combat est compté depuis le début du combat.
- [ ] AC6 — Un joueur sans aucun buff ni debuff affiche une section vide explicite.

### Dependencies
s07-player-spell-breakdown

### Agentic notes
- AC3, AC4 et AC5 sont les trois cas qui faussent systématiquement un calcul de présence : recouvrement, fin de combat, application antérieure.
- Les événements concernés sont `SPELL_AURA_APPLIED`, `SPELL_AURA_REMOVED` et leurs variantes de rafraîchissement.

---

## Story s09-fight-timeline-chart — Voir le DPS au fil du combat
Source: docs/prd.md

**As a** joueur **I want** un graphique de DPS au fil du combat **so that** je voie les moments où je baisse.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — La page d'un combat affiche un graphique du DPS dans le temps pour mon personnage.
- [ ] AC2 — Quand mon personnage est un soigneur, le graphique montre son DPS et un message indique que le suivi des soins n'est pas encore pris en charge.
- [ ] AC3 — L'axe du temps couvre la durée du combat utilisée pour les totaux, et les deux concordent.
- [ ] AC4 — Sur un combat court comme sur un combat long, l'intervalle d'échantillonnage s'adapte à la durée du combat et sa valeur est indiquée sur le graphique.
- [ ] AC5 — Un combat trop court pour produire plus d'un point affiche un message plutôt qu'un graphique vide.

### Dependencies
s04-fight-damage-by-player

### Agentic notes
- Le HPS dans le temps arrive avec s06, placée après s14 (décision du porteur : lot initial pour les DPS seulement).
- Le graphique est aussi lu par l'assistant IA (s11) : les séries doivent être disponibles comme données, pas seulement dessinées.
- AC3 évite le défaut classique : un graphique qui ne raconte pas la même histoire que les totaux.

---

## Story s10-boss-progress-history — Suivre ma progression sur un boss
Source: docs/prd.md

**As a** joueur **I want** voir mes essais successifs sur un même boss **so that** je sache si je progresse.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — Une page liste mes essais sur un boss donné à une difficulté donnée, du plus ancien au plus récent, avec la date et mon chiffre clé.
- [ ] AC2 — L'écart entre deux essais consécutifs est affiché **en pourcentage** de mon chiffre clé.
- [ ] AC3 — Un seul essai sur ce boss affiche l'essai sans écart, avec une mention explicite plutôt qu'un écart de 0 %.
- [ ] AC4 — Deux essais de difficultés différentes ne sont jamais comparés entre eux : chaque difficulté a sa propre progression.
- [ ] AC5 — Un personnage tank affiche ses essais sans chiffre clé ni écart, avec la raison indiquée.
- [ ] AC6 — Les essais d'un autre joueur n'apparaissent pas dans ma progression.
- [ ] AC7 — **Seuls les essais d'un même personnage dans une même spécialisation sont comparés entre eux.** Un essai joué avec un autre personnage, ou avec le même personnage dans une autre spécialisation, ouvre une progression séparée et n'entre jamais dans le calcul d'un écart.
- [ ] AC8 — Un personnage soigneur affiche ses essais sans chiffre clé ni écart, avec un message qui dit que les soigneurs ne sont pas encore pris en charge.

### Dependencies
s03-choose-my-character, s04-fight-damage-by-player

### Agentic notes
- C'est la story qui rend l'hypothèse du PRD mesurable : sans elle, aucune progression n'est observable.
- AC4 s'appuie sur la définition de « même difficulté » en tête de ce document — niveau de clé compris pour un Mythique+.
- AC7 est une décision du porteur : une progression se mesure sur le même personnage dans la même spécialisation. Comparer un DPS à un HPS, ou deux spécialisations entre elles, donnerait un écart sans aucun sens. Les écarts repris par s14 (AC5) et s24 (AC3) héritent de cette règle.

---

## Story s11-connect-ai-assistant — Brancher mon assistant IA sur le site
Source: docs/prd.md

**As a** joueur qui utilise un assistant IA **I want** brancher mon assistant sur le site **so that** il lise le résumé de mes combats.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Une page « Brancher mon assistant IA » donne l'adresse du serveur MCP et les étapes pour l'assistant retenu à l'architecture.
- [ ] AC2 — Un assistant qui se branche doit passer par la connexion à mon compte ; sans elle, aucun outil ne renvoie de données.
- [ ] AC3 — L'outil « lister mes combats » ne renvoie que mes combats (boss, difficulté, résultat, date).
- [ ] AC4 — L'outil « lire le résumé d'un combat » renvoie le résumé chiffré de mon personnage : dégâts, détail des sorts, buffs et debuffs, DPS dans le temps.
- [ ] AC5 — Demander le résumé d'un combat d'un autre joueur renvoie « introuvable ».
- [ ] AC6 — Le résumé ne contient jamais les événements bruts du log.
- [ ] AC7 — Depuis le site, je peux couper l'accès de mon assistant ; ensuite, ses appels sont refusés.
- [ ] AC8 — Pour un personnage soigneur, le résumé le signale : les soins ne sont pas encore pris en charge, et seuls ses dégâts sont résumés.

### Dependencies
s03-choose-my-character, s07-player-spell-breakdown, s08-fight-buffs-debuffs, s09-fight-timeline-chart

### Agentic notes
- **Risque (4)** : sécurité et compatibilité. Connexion par compte d'un serveur MCP distant, cloisonnement strict des données entre joueurs, et **prise en charge réelle par les assistants visés à vérifier en recherche** — ne pas la supposer.
- L'assistant ciblé par AC1 est nommé à `/ztp-architect`, avant le plan de cette story.
- Le site ne paie aucune IA : il expose des outils, il ne raisonne pas.
- Le résumé doit rester court : il est lu par une IA dont la mémoire de travail est limitée.

---

## Story s12-admin-write-doctrine — Rédiger la doctrine de coaching (admin)
Source: docs/prd.md

**As a** administrateur **I want** rédiger et mettre à jour la doctrine de coaching **so that** les conseils des assistants suivent notre méthode.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Un compte administrateur accède à une page d'édition de la doctrine et y enregistre un texte de consignes d'analyse.
- [ ] AC2 — Un compte joueur qui tente d'ouvrir cette page est refusé, et l'appel direct de l'enregistrement est refusé aussi.
- [ ] AC3 — Enregistrer une nouvelle version **la rend active immédiatement**, conserve les précédentes et indique laquelle est active.
- [ ] AC4 — Une doctrine vide, ou dépassant la taille maximale **fixée en recherche**, est refusée avec un message clair.
- [ ] AC5 — La page indique la date et l'auteur de la version active.

### Dependencies
s01-sign-up-sign-in

### Agentic notes
- **Risque (4)** : rôles. **C'est la story qui introduit le rôle administrateur et la première frontière d'autorisation du produit.** AC2 n'est pas un détail : c'est la règle métier que toutes les stories admin suivantes réutiliseront.
- Le PRD exclut explicitement l'édition de la doctrine par un joueur.
- Comment le premier compte administrateur est désigné est une **décision d'architecture**, pas un choix de cette story.
- La doctrine est le cœur de la propriété intellectuelle du produit : elle se modifie sans redéploiement.

---

## Story s13-serve-doctrine-to-assistant — Servir la doctrine à l'assistant du joueur
Source: docs/prd.md

**As a** joueur **I want** que mon assistant reçoive les consignes d'analyse du site **so that** ses conseils suivent une méthode plutôt que son intuition.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — Un assistant branché peut lire la doctrine de coaching active, en plus du résumé d'un combat.
- [ ] AC2 — La doctrine servie est la version active au moment de l'appel : enregistrer une nouvelle version (s12 AC3) change ce que l'assistant reçoit ensuite, sans redéploiement.
- [ ] AC3 — Un assistant non connecté à un compte ne peut pas lire la doctrine.
- [ ] AC4 — Aucune doctrine active enregistrée : l'appel renvoie une réponse explicite « aucune doctrine disponible », et la lecture du résumé d'un combat continue de fonctionner.
- [ ] AC5 — La doctrine est servie comme un contenu de consignes, jamais mélangée aux chiffres du résumé d'un combat.

### Dependencies
s11-connect-ai-assistant, s12-admin-write-doctrine

### Agentic notes
- AC4 est la garantie que la doctrine est un **plus** et non un point de rupture : le produit sans elle vaut encore le résumé brut.
- La forme exacte sous laquelle la doctrine est servie (outil dédié ou autre primitive du protocole) est à **vérifier en recherche** : la prise en charge diffère d'un assistant à l'autre. Le repli sûr est un outil ordinaire, lu par tous les clients.
- AC5 protège contre le mélange consignes / données, qui fait raisonner l'IA de travers.

---

## Story s14-ai-advice-on-fight — Recevoir et garder les conseils de mon assistant
Source: docs/prd.md

**As a** joueur **I want** que mon assistant enregistre ses conseils sur le site **so that** je les retrouve sur le combat et dans ma progression.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — L'outil « enregistrer un conseil » attache un texte au combat indiqué, à mon nom.
- [ ] AC2 — La page du combat affiche les conseils reçus, avec leur date.
- [ ] AC3 — Enregistrer un conseil sur le combat d'un autre joueur est refusé.
- [ ] AC4 — Un conseil contenant du code ou du balisage s'affiche comme du texte, sans être exécuté.
- [ ] AC5 — Dans ma progression (s10), les essais qui ont reçu un conseil sont signalés.
- [ ] AC6 — Un conseil vide, ou dépassant la taille maximale **fixée en recherche**, est refusé avec une réponse explicite.

### Dependencies
s10-boss-progress-history, s11-connect-ai-assistant

### Agentic notes
- Le texte vient d'une IA externe : **le traiter comme une donnée non fiable**. AC4 est la story qui le prouve.
- AC5 est ce qui rend le signal de l'hypothèse mesurable : sans le marquage, impossible de dire quels essais ont été conseillés.

---

## Story s06-fight-healing-by-player — Prendre en charge les soigneurs : soins, HPS et coaching
Source: docs/prd.md

**As a** joueur soigneur **I want** voir les soins, le HPS et le surplus de soin de chaque joueur, et retrouver mes soins partout où le site montre mes chiffres **so that** je juge l'efficacité des soigneurs et que mon assistant me conseille aussi sur mes soins.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — La page d'un combat liste les joueurs avec leurs soins utiles, leur HPS et leur surplus de soin, triés par soins utiles décroissants.
- [ ] AC2 — Le surplus de soin est exclu des soins utiles et affiché séparément.
- [ ] AC3 — Les dégâts absorbés par un bouclier sont comptés comme soins du joueur qui a posé le bouclier.
- [ ] AC4 — Les soins d'un familier ou d'une invocation sont comptés dans ceux de son propriétaire.
- [ ] AC5 — Sur un extrait de log de référence, les soins utiles de chaque joueur correspondent à ceux de Warcraft Logs pour le même combat, à la tolérance fixée en recherche.
- [ ] AC6 — Un combat sans aucun événement de soin affiche une liste vide explicite, pas une erreur.
- [ ] AC7 — Tous les joueurs présents dans le combat sont affichés nommés, selon la même règle qu'en s04 AC7.
- [ ] AC8 — Le détail des sorts d'un joueur (s07) donne aussi, pour chaque sort de soin, son nombre d'utilisations et son total de soins utiles ; la somme de ses sorts de soin égale son total de soins utiles dans la liste.
- [ ] AC9 — Le graphique du combat (s09) montre le HPS dans le temps quand mon personnage est un soigneur.
- [ ] AC10 — La progression d'un soigneur (s10) porte sur son HPS : chiffre clé et écart en %, avec les mêmes règles que pour un DPS.
- [ ] AC11 — Le résumé lu par l'assistant IA (s11) contient, pour un soigneur, ses soins utiles, le détail de ses sorts de soin et son HPS dans le temps.
- [ ] AC12 — Les messages « soigneurs pas encore pris en charge » de s09, s10 et s11 ne s'affichent plus.

### Dependencies
s04-fight-damage-by-player, s07-player-spell-breakdown, s09-fight-timeline-chart, s10-boss-progress-history, s11-connect-ai-assistant

### Agentic notes
- **Placée après s14 par décision du porteur** : le lot initial ne prend en charge que les DPS. Cette story ajoute les soigneurs à des écrans qui existent déjà (s07, s09, s10, s11) : les compléter, ne pas les dupliquer.
- Taille : si le plan dépasse une dizaine de tâches, découper en deux (les soins du combat d'un côté, le soigneur dans les écrans existants de l'autre).
- La tolérance d'AC5 est fixée **en recherche**, comme celle de s04 AC4, et pas inventée au plan.
- La référence d'AC5 vient de la même fixture figée que s04 AC4, obtenue de la même façon : totaux relevés à la main sur Warcraft Logs, extrait court à noms fictifs, aucun appel à l'API pendant un test.
- **Risque** : justesse des chiffres, et les soins sont plus piégeux que les dégâts. Absorptions (`SPELL_ABSORBED`) attribuées au poseur du bouclier ; surplus présent dans `SPELL_HEAL` et `SPELL_PERIODIC_HEAL`.
- Réutiliser la mécanique de rattachement des familiers posée par s04 plutôt que la réécrire.

---

## Story s15-compare-with-opt-in — Me comparer aux autres joueurs qui l'acceptent
Source: docs/prd.md

**As a** joueur **I want** comparer mon chiffre clé à celui d'autres joueurs du site sur le même boss **so that** je sache où j'en suis.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — Un réglage de mon compte, désactivé par défaut, autorise la comparaison de mes combats par d'autres joueurs.
- [ ] AC2 — Depuis la page d'un de mes combats, la comparaison montre **le chiffre clé de ce combat-là** (pas mon meilleur ni mon dernier essai) face, sur le même boss et la même difficulté, à ceux des joueurs ayant activé le réglage et tenant **le même rôle** que moi (DPS avec DPS, soigneur avec soigneur), avec la classe et la spécialisation de chacun affichées.
- [ ] AC3 — Je peux restreindre la comparaison à ma seule spécialisation ; si personne ne correspond, le message le dit et laisse la comparaison par rôle disponible.
- [ ] AC4 — Quand un joueur comparable a plusieurs combats sur ce boss et cette difficulté, **son meilleur chiffre clé** est retenu, et l'écran le dit.
- [ ] AC5 — Un joueur qui n'a pas activé le réglage n'apparaît dans **aucune comparaison entre joueurs du site**, sous aucune forme, et ses combats ne peuvent être ni recherchés ni consultés par un autre joueur. Sa présence nominative dans le log qu'un autre joueur a téléversé n'est pas une comparaison : elle reste affichée (s04 AC7).
- [ ] AC6 — Retirer mon accord me fait disparaître des comparaisons des autres dès l'appel suivant.
- [ ] AC7 — Aucun joueur comparable : un message explicite, pas un écran vide.
- [ ] AC8 — La comparaison ne révèle du joueur comparé que son chiffre clé, le nom de son personnage, sa classe et sa spécialisation, jamais son e-mail.
- [ ] AC9 — **Les tanks ne sont pas pris en charge pour le moment** : sur un combat joué avec un tank, la comparaison n'est pas proposée et un message dit que les tanks ne sont pas encore pris en charge. Un tank n'est jamais comparé sur un autre chiffre (DPS, par exemple).

### Dependencies
s10-boss-progress-history

### Agentic notes
- AC1 et AC5 traduisent une contrainte RGPD du PRD : l'opt-in est **désactivé par défaut** et retirable. Ce n'est pas un réglage de confort.
- **Pourquoi le rôle et non la classe.** Le PRD dit seulement « sur le même boss ». Filtrer d'emblée sur classe + spécialisation viderait la fonction : au lancement, trouver un autre Mage Givre opt-in sur le même boss à la même difficulté est improbable. Le rôle est le plus petit filtre qui garde le chiffre clé comparable — on ne compare pas un DPS à un HPS — et AC3 offre le resserrage par spécialisation quand les données le permettent. Interprétation volontaire, validée par le porteur.
- AC4 lève une ambiguïté qui, non tranchée, rend la comparaison non reproductible.
- Au lancement, il n'y aura personne à qui se comparer : AC7 n'est pas un cas limite, c'est l'état normal des premières semaines.

---

## Story s16-ai-coaching-weekly-limit — Limiter le coaching gratuit à 3 par semaine
Source: docs/prd.md

**As a** porteur du produit **I want** limiter le coaching des comptes sans abonnement **so that** l'abonnement ait une raison d'être.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — Un compte soumis à la limite peut faire 3 coachings par semaine ; le 4ᵉ est refusé avec un message qui dit quand le compteur se réinitialise.
- [ ] AC2 — Lister ses combats n'est pas décompté : seule la lecture du résumé d'un combat par l'assistant l'est, **une seule fois par combat et par semaine**. Relire le résumé d'un combat déjà décompté cette semaine ne décompte rien de plus.
- [ ] AC3 — Le site affiche à un compte soumis à la limite combien de coachings lui restent cette semaine.
- [ ] AC4 — Le compteur se réinitialise **le lundi à 00:00 UTC**, et cette règle est affichée au joueur.
- [ ] AC5 — Un appel refusé pour dépassement ne consomme rien et ne renvoie pas le résumé.
- [ ] AC6 — Deux appels simultanés sur le dernier coaching disponible n'en laissent passer qu'un.

### Dependencies
s11-connect-ai-assistant

### Agentic notes
- AC2 est la définition même du produit payant : elle vient du PRD, elle ne s'invente pas.
- AC6 est le piège classique d'un quota : sans lui, la limite se contourne.
- **À la livraison de cette story, l'abonnement n'existe pas encore : tous les comptes sont soumis à la limite.** C'est pourquoi les critères disent « un compte soumis à la limite » et non « un compte sans abonnement », qui désignerait un état inexistant. C'est s17 qui introduit la levée pour les abonnés (AC6) et l'affichage « illimité » (AC7).
- La règle de semaine d'AC4 est fixée ici, pas au plan : lundi 00:00 UTC. Un fuseau fixe évite qu'un joueur gagne ou perde un coaching selon où il se trouve.

---

## Story s17-subscribe — M'abonner pour un coaching illimité
Source: docs/prd.md

**As a** joueur **I want** m'abonner à 5,99 € par mois **so that** j'aie un coaching IA illimité.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Une page d'abonnement annonce le prix de 5,99 € par mois et ce qu'il comprend.
- [ ] AC2 — La page d'abonnement indique que **l'abonnement à l'assistant IA du joueur lui-même n'est pas compris**.
- [ ] AC3 — Un visiteur non connecté qui demande à s'abonner est d'abord envoyé vers la connexion, puis ramené à l'abonnement.
- [ ] AC4 — **Le compte ne devient abonné que sur une confirmation du prestataire de paiement reçue et vérifiée côté serveur** ; une confirmation dont la signature est invalide est rejetée et ne change rien. Le retour du navigateur après paiement ne suffit pas.
- [ ] AC5 — Une même confirmation du prestataire reçue deux fois ne crée qu'un seul abonnement et ne débite pas deux fois.
- [ ] AC6 — Un abonné actif n'est plus soumis à la limite de 3 coachings par semaine.
- [ ] AC7 — Le compteur de coachings affiche « illimité » à un abonné, et non un nombre restant.
- [ ] AC8 — Un paiement refusé ou abandonné laisse le compte sans abonnement, avec un message clair et aucune limite levée.
- [ ] AC9 — Un compte déjà abonné qui relance l'abonnement est informé qu'il l'est déjà, et aucun nouveau paiement ne lui est proposé.
- [ ] AC10 — Le site ne conserve aucune donnée de carte bancaire.
- [ ] AC11 — **L'ouverture de l'abonnement au public est commandée par un réglage, fermé par défaut.** Fermé : la page d'abonnement affiche que l'abonnement n'est pas encore ouvert, et aucun paiement ne peut être lancé. Ouvert : le parcours des critères ci-dessus s'applique.

### Dependencies
s01-sign-up-sign-in, s16-ai-coaching-weekly-limit

### Agentic notes
- **Risque (4)** : paiement récurrent par prestataire externe. Les états à couvrir sont un abonnement actif, un paiement refusé et un compte déjà abonné ; la résiliation et l'échec de renouvellement appartiennent à s18.
- **Le retour du navigateur après paiement ne prouve rien.** Seule une notification signée du prestataire, vérifiée côté serveur, rend un compte abonné (AC4) — sinon l'abonnement se contourne en rejouant l'adresse de retour. Et le prestataire peut envoyer la même notification plusieurs fois, d'où AC5.
- La page de paiement est fournie par le prestataire : aucune donnée de carte ne passe par le site ni n'y est conservée (AC10, contrainte du PRD). Le produit exact du prestataire se fixe **en recherche**.
- Développement et tests en **mode test** du prestataire uniquement. Les clés vont dans `.env.local`, jamais dans le dépôt ni dans une page.
- AC11 est un **réglage**, pas une date ni un jalon : il se teste dans ses deux états, et aucune story ultérieure n'a besoin de le contredire. Ouvrir ce réglage est une décision humaine, hors code, qui demande **deux** choses réunies : la résiliation livrée (s18) — sinon on vend un abonnement que personne ne peut arrêter — et le **statut juridique**, que le PRD déclare pas encore en place. Ni l'une ni l'autre n'est un critère de cette story.

---

## Story s18-manage-subscription — Gérer et résilier mon abonnement
Source: docs/prd.md

**As a** abonné **I want** voir et résilier mon abonnement **so that** je garde la main sur ce que je paie.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Une page de mon compte affiche l'état de mon abonnement et la date de sa prochaine échéance.
- [ ] AC2 — Je peux résilier ; l'écran confirme la résiliation et annonce jusqu'à quand l'accès reste ouvert.
- [ ] AC3 — Un abonnement résilié reste actif jusqu'à la fin de la période déjà payée, puis le compte repasse à 3 coachings par semaine.
- [ ] AC4 — Un échec de renouvellement repasse le compte en non abonné et le lui dit, sans supprimer ses données.
- [ ] AC5 — Un compte sans abonnement voit sur cette page qu'il n'en a pas, avec un lien vers l'abonnement.
- [ ] AC6 — Résilier deux fois de suite ne produit ni erreur ni double traitement.

### Dependencies
s16-ai-coaching-weekly-limit, s17-subscribe

### Agentic notes
- **Risque (4)** : les états du cycle de vie d'un abonnement arrivent de l'extérieur et pas toujours dans l'ordre. AC4 et AC6 sont là pour ça.
- Cette story livrée, **l'une des deux conditions pour ouvrir le réglage d'AC11 de s17 est remplie** ; l'autre est le statut juridique. Ouvrir ce réglage reste une décision humaine, hors de cette story : aucune AC d'ici ne contredit s17.
- Le PRD ne prévoit pas la consultation des factures : hors périmètre tant qu'un intent ne l'ajoute pas.

---

## Story s19-my-warcraftlogs-access — Renseigner mon accès Warcraft Logs
Source: docs/prd.md

**As a** abonné **I want** renseigner mon propre accès à l'API Warcraft Logs **so that** le site puisse comparer mes combats aux meilleurs joueurs.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Un abonné renseigne son accès Warcraft Logs depuis son compte ; le site vérifie qu'il fonctionne avant de l'accepter.
- [ ] AC2 — Un accès invalide est refusé avec un message clair et rien n'est conservé.
- [ ] AC3 — Un accès accepté n'est jamais réaffiché en clair : la page indique seulement qu'un accès est enregistré, et depuis quand.
- [ ] AC4 — Je peux retirer mon accès ; il est effacé, et la page indique qu'aucun accès n'est enregistré.
- [ ] AC5 — Un compte sans abonnement ne peut pas enregistrer d'accès : le formulaire ne lui est pas proposé et l'appel direct de l'enregistrement est refusé. **Il voit en revanche si un accès est déjà enregistré et peut le retirer (AC4)**, par exemple après la fin de son abonnement.

### Dependencies
s17-subscribe

### Agentic notes
- **Risque (4)** : intégration tierce. L'accès est vérifié auprès de l'API Warcraft Logs (AC1) et se conserve comme un secret (AC3).
- Ce que devient la comparaison quand l'accès manque ou est révoqué côté Warcraft Logs appartient à s20 (AC3 et AC8) : s19 ne livre que l'enregistrement de l'accès.
- **Le site n'a pas de clé propre** : c'est une décision de périmètre du PRD, et elle supprime le risque de quota global. Ne jamais introduire de clé de repli côté site.
- L'accès est une **donnée sensible** : conservé sans jamais être réaffiché (AC3), supprimé avec le compte (s21).
- La forme exacte de cet accès côté Warcraft Logs (clé simple, ou identifiant et secret), ses limites d'appels et ce que ses conditions d'utilisation disent d'un usage par un tiers sont **à vérifier en recherche avant le plan de cette story**. Si les conditions l'interdisent, s19 et s20 s'arrêtent et remontent au porteur.

---

## Story s20-compare-with-top-players — Me comparer aux meilleurs joueurs de ma spé
Source: docs/prd.md

**As a** abonné **I want** comparer mon combat aux meilleurs joueurs de ma spécialisation **so that** je voie ce que font ceux qui réussissent.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Sur un de mes combats, un abonné ayant renseigné son accès voit son chiffre clé face à **la moyenne du chiffre clé des 10 meilleurs joueurs des régions EU et NA réunies**, de sa classe et spécialisation, sur le même boss et la même difficulté. S'il y en a moins de 10, la moyenne porte sur ceux qui existent et l'écran indique combien.
- [ ] AC2 — L'écart entre mon chiffre clé et cette moyenne est affiché en pourcentage de la moyenne, et la date de la référence utilisée est indiquée.
- [ ] AC3 — Un compte sans abonnement, ou sans accès renseigné, voit un message qui dit laquelle des deux conditions manque, pas un écran vide.
- [ ] AC4 — Warcraft Logs indisponible ou quota de l'abonné épuisé : un message clair, et le reste de la page du combat continue de s'afficher.
- [ ] AC5 — Aucune référence disponible pour cette classe, spécialisation, boss et difficulté : un message explicite.
- [ ] AC6 — L'assistant IA branché peut lire cette comparaison pour mes combats.
- [ ] AC7 — Un personnage tank voit que la comparaison ne s'applique pas à lui, avec la raison.
- [ ] AC8 — Un accès devenu invalide ou révoqué côté Warcraft Logs produit un message clair qui invite à le renseigner de nouveau, et le reste de la page du combat continue de s'afficher.

### Dependencies
s10-boss-progress-history, s11-connect-ai-assistant, s19-my-warcraftlogs-access

### Agentic notes
- **Risque (4)** : dépendance à une API tierce appelée avec l'accès d'un joueur. AC4 est le cas normal, pas l'exception — un quota personnel s'épuise.
- La référence d'AC1 (moyenne des 10 premiers, EU et NA réunies) est une décision du porteur. Que l'API Warcraft Logs permette de filtrer par région et de lire ces 10 chiffres est **à vérifier en recherche avant le plan** ; si ce n'est pas possible, remonter au porteur plutôt que changer la référence.
- Le PRD limite strictement l'usage de l'API à cette comparaison : aucun import de rapport, aucun classement.
- AC6 ferme la boucle du coaching : la comparaison n'a de valeur que si l'assistant peut s'appuyer dessus.

---

## Story s21-delete-my-account — Supprimer mon compte et toutes mes données
Source: docs/prd.md

**As a** joueur **I want** supprimer mon compte et toutes mes données **so that** j'exerce mon droit à l'effacement.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Une page de mon compte propose la suppression, avec une confirmation explicite avant d'agir.
- [ ] AC2 — Après suppression, la connexion avec mes anciens identifiants est refusée.
- [ ] AC3 — La suppression efface **mon compte lui-même, dont mon e-mail et mes identifiants**, ainsi que mes logs, mes combats, mes conseils, mes personnages, mon accès Warcraft Logs, mon réglage d'opt-in, mon compteur de coachings et les données d'abonnement gardées par le site. Une désactivation ne suffit pas : après suppression, plus aucune donnée rattachée à mon compte ne reste chez le site, sauf l'exception d'AC9.
- [ ] AC4 — Après suppression, je n'apparais plus dans aucune comparaison d'un autre joueur.
- [ ] AC5 — Un abonnement actif est résilié par la suppression, et le prestataire de paiement n'est plus sollicité ensuite.
- [ ] AC6 — Les appels de mon assistant IA sont refusés après la suppression.
- [ ] AC7 — Annuler à la confirmation ne supprime rien.
- [ ] AC8 — **Le dernier administrateur ne peut pas supprimer son compte** : la suppression est refusée avec un message qui le dit. Un administrateur qui n'est pas le dernier peut supprimer le sien.
- [ ] AC9 — Les versions de doctrine écrites par un administrateur supprimé sont conservées, avec un auteur affiché « administrateur supprimé » : aucune donnée personnelle de l'auteur n'y reste.

### Dependencies
s01-sign-up-sign-in, s02-upload-log-list-fights, s03-choose-my-character, s11-connect-ai-assistant, s12-admin-write-doctrine, s14-ai-advice-on-fight, s15-compare-with-opt-in, s16-ai-coaching-weekly-limit, s17-subscribe, s18-manage-subscription, s19-my-warcraftlogs-access

### Agentic notes
- **Risque (4)** : paiement. L'effacement traverse toutes les stories qui créent de la donnée, résilie l'abonnement chez le prestataire de paiement (AC5) et coupe l'accès MCP (AC6).
- Placée après toutes les stories qui créent de la donnée : **une suppression incomplète est un manquement RGPD**, et AC3 doit couvrir tout ce qui existe à ce moment-là.
- Toute story ajoutée plus tard qui stocke une donnée personnelle doit compléter AC3. À rappeler à sa revue.
- AC5 évite le pire des cas : un compte supprimé qui continue d'être débité.
- Effacer « mes personnages » ne touche pas aux logs envoyés par d'autres joueurs où mon personnage apparaît nommé : ces logs leur appartiennent (règle du PRD, voir s04 AC7).
- AC8 et AC9 sont des décisions du porteur : même logique que s22 AC5 (ne jamais perdre tout accès administrateur).

---

## Story s22-admin-manage-users — Gérer les utilisateurs (admin)
Source: docs/prd.md

**As a** administrateur **I want** voir les comptes et désactiver un compte abusif **so that** je protège le site.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Un administrateur voit la liste des comptes avec leur date de création et leur état (actif, désactivé, abonné ou non).
- [ ] AC2 — Il désactive un compte ; ce compte ne peut plus se connecter, ses appels d'assistant sont refusés et il n'apparaît plus dans les comparaisons entre joueurs (s15).
- [ ] AC3 — Il réactive un compte désactivé, qui peut se reconnecter.
- [ ] AC4 — Un compte joueur ne peut ni ouvrir cette page ni appeler la désactivation.
- [ ] AC5 — Un administrateur ne peut pas se désactiver lui-même.
- [ ] AC6 — **Désactiver un compte abonné résilie son abonnement chez le prestataire de paiement** : il n'est plus débité ensuite. Réactiver le compte ne réabonne pas.
- [ ] AC7 — À la demande du titulaire d'un compte désactivé, un administrateur peut supprimer ce compte, avec le même effacement que s21 (AC3, AC5).

### Dependencies
s11-connect-ai-assistant, s12-admin-write-doctrine, s15-compare-with-opt-in, s17-subscribe, s18-manage-subscription, s21-delete-my-account

### Agentic notes
- **Risque (4)** : paiement. Désactiver un abonné résilie son abonnement chez le prestataire (AC6), décision du porteur. Le rôle admin, lui, est porté par s12 et seulement réutilisé ici.
- AC7 garde au titulaire d'un compte désactivé son droit RGPD à l'effacement, qu'il ne peut plus exercer lui-même puisqu'il ne peut plus se connecter.
- Le rôle administrateur et sa frontière d'autorisation existent déjà grâce à s12 : les réutiliser, ne pas en créer une seconde.
- Désactiver n'est pas supprimer : la suppression reste le droit du joueur (s21), exercé par l'admin à sa demande s'il est désactivé (AC7).
- AC5 évite de perdre tout accès administrateur par une fausse manœuvre.

---

## Story s23-admin-delete-log — Supprimer un log (admin)
Source: docs/prd.md

**As a** administrateur **I want** retirer un log problématique **so that** le site reste propre.

### Complexity
3

### Acceptance criteria
- [ ] AC1 — Un administrateur voit la liste des logs envoyés sur le site, avec pour chacun son propriétaire, sa date d'envoi et les boss concernés.
- [ ] AC2 — Il peut restreindre cette liste à un joueur ou à un boss donné, pour retrouver un log précis.
- [ ] AC3 — Il retire un log ; celui-ci n'apparaît plus ni chez son propriétaire, ni dans les comparaisons, ni dans les outils de l'assistant IA (s11).
- [ ] AC4 — Les combats, chiffres et conseils rattachés à ce log sont retirés avec lui.
- [ ] AC5 — La progression du joueur sur chaque boss concerné se recalcule sans les essais retirés.
- [ ] AC6 — Le retrait demande une confirmation explicite.
- [ ] AC7 — Un compte joueur ne peut ni ouvrir cette liste ni appeler le retrait administrateur, quel que soit le log visé.

### Dependencies
s02-upload-log-list-fights, s10-boss-progress-history, s12-admin-write-doctrine, s14-ai-advice-on-fight, s15-compare-with-opt-in

### Agentic notes
- AC1 et AC2 délivrent la moitié « voir les logs » de la ligne du PRD : sans point d'entrée, le retrait d'AC3 n'est pas atteignable et la story ne se livre pas de bout en bout.
- **Notée 3 et non 4** : le signal « rôles » est porté par s12 ; ici il est réutilisé (AC7). La note vient de la logique métier : retrait en cascade (AC4) et progression recalculée (AC5).
- AC5 est le piège : retirer un log sans recalculer la progression laisse des écarts faux à l'écran.
- Le rôle administrateur et sa frontière d'autorisation existent déjà grâce à s12 : les réutiliser pour AC7, ne pas en créer une seconde.
- Référence : aucune ; c'est une fonction de modération propre à ce produit.

---

## Story s24-share-fight-discord — Partager un combat sur Discord
Source: docs/prd.md

**As a** joueur **I want** publier mon combat dans un salon Discord **so that** ma guilde voie ma progression.

### Complexity
4

### Acceptance criteria
- [ ] AC1 — Dans mes paramètres, j'enregistre l'adresse de webhook d'un salon Discord ; **une adresse qui n'est pas un webhook Discord est refusée** avec un message, et rien n'est conservé.
- [ ] AC2 — Sans adresse de webhook enregistrée, le bouton de partage invite à en configurer une.
- [ ] AC3 — Depuis la page d'un de mes combats, le partage publie dans ce salon : boss, difficulté, résultat, mon chiffre clé, l'écart en % avec mon essai précédent et mon dernier conseil.
- [ ] AC4 — Un combat sans conseil enregistré est publié sans la ligne de conseil, pas avec une ligne vide.
- [ ] AC5 — Un premier essai sans essai précédent est publié sans écart de progression, avec une mention explicite.
- [ ] AC6 — **Un conseil contenant une mention Discord (`@everyone`, `@here`, un rôle ou un membre) est publié sans notifier personne.**
- [ ] AC7 — Un conseil plus long que la limite d'un message Discord est tronqué, et le message publié reste lisible.
- [ ] AC8 — Discord injoignable ou message refusé : un message clair, et le reste de la page du combat continue de s'afficher.
- [ ] AC9 — Le message publié ne contient ni mon e-mail, ni les chiffres d'un autre joueur.
- [ ] AC10 — Publier un combat qui n'est pas le mien est refusé.
- [ ] AC11 — Supprimer mon compte supprime l'adresse de webhook enregistrée.
- [ ] AC12 — **Les tanks ne sont pas pris en charge pour le moment** : sur un combat joué avec un tank, le partage n'est pas proposé, un message dit que les tanks ne sont pas encore pris en charge, et rien n'est publié.

### Dependencies
s10-boss-progress-history, s14-ai-advice-on-fight, s21-delete-my-account

### Agentic notes
- **Risque (4)** : intégration externe. Le serveur appelle Discord avec une adresse fournie par l'utilisateur (AC1) et publie un texte non fiable venu de l'IA (AC6, AC7).
- Le PRD exclut tout bot Discord, toute liaison d'un compte Discord et toute autre plateforme : un envoi de message vers un webhook, rien de plus. L'adresse du webhook se crée dans les paramètres du salon (Intégrations).
- **Le serveur n'appelle jamais une autre adresse que `discord.com/api/webhooks/…`.** Une adresse fournie par l'utilisateur et appelée telle quelle ouvre une classe d'attaque (requête sortante forgée vers une cible choisie par l'utilisateur). AC1 valide l'adresse, et la validation se fait côté serveur avant chaque envoi, pas seulement à l'enregistrement.
- **L'adresse du webhook est un secret** : quiconque la connaît peut publier dans le salon. Jamais réaffichée en entier, jamais journalisée.
- Le conseil vient d'une IA externe : donnée non fiable. AC6 et AC7 sont les deux conséquences — une mention injectée dans un conseil notifierait une guilde entière, et un conseil long serait refusé par Discord (limite de 2 000 caractères par message).
- AC4 et AC5 sont les deux cas limites qui, non traités, publient un message incohérent — c'est ce qui se partage publiquement, donc ce qui se voit.
- AC11 complète la suppression de compte (s21) sans créer de référence avant : c'est la story qui crée la donnée qui porte son effacement.
- Cette story est aussi le canal de recrutement des testeurs annoncé dans les critères de succès du PRD.
