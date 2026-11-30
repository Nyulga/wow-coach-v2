# Brief projet — Wow Coach V2

> Statut : **v1.0 — aligné sur `docs/prd.md`**
> Ce brief a servi de source au PRD (`/ztp-prd`, 2026-11-30). Le **PRD est désormais le document
> de référence du périmètre** ; ce brief garde l'intention d'origine et les décisions qui l'ont
> façonnée. En cas de contradiction, c'est le PRD qui fait foi.
> Dernière mise à jour : 2026-11-30

## 1. L'idée en une phrase

Un Warcraft Logs refait à neuf — upload et analyse de combat logs World of Warcraft Retail —
avec par-dessus une couche de **coaching de joueur** : comparaison aux meilleurs, conseils
actionnables, et mesure de la progression dans le temps.

## 2. Le problème

Warcraft Logs dit **ce qui s'est passé** mais pas **quoi faire pour progresser**.
Le joueur lit des tableaux de chiffres et doit en déduire seul ses axes de travail.
Il n'a aucun suivi de sa propre évolution d'une semaine à l'autre.

Ce que ça lui coûte : du temps perdu dans des logs et des guides sans savoir quoi changer,
des essais ratés répétés sur le même boss, et sa place en groupe quand ses chiffres le font
refuser en raid.

## 3. Pour qui

Le joueur de WoW **Retail** qui veut progresser sur son personnage (DPS ou heal), en raid ou en
donjon **Mythique+**, qui accepte de téléverser ses combat logs, et qui **utilise déjà un
assistant IA** (Claude, ChatGPT…).

**Joueur individuel uniquement.** Pas de vue guilde, pas de vue raid leader, pas de rôle coach.

Premier utilisateur réel : moi.

## 4. Ce que fait le produit

### a. Le socle : un Warcraft Logs
- Upload des combat logs directement sur la plateforme.
- Parsing et calcul des statistiques de combat.
- Interface de consultation — **refaite, c'est un axe de différenciation assumé**.
- Le site affiche avec quel patch du jeu ses chiffres sont justes, et **refuse** un log dont le
  format n'est pas pris en charge plutôt que d'afficher des chiffres faux.

### b. Le plus : le coaching
- **Comparatif statistique** du joueur par rapport aux meilleurs joueurs (même classe, même spé,
  même boss, même difficulté), via l'API Warcraft Logs.
- Comparaison aussi avec les autres joueurs du site, **entre ceux qui ont donné leur accord
  (opt-in)** et eux seuls.
- Génération de **conseils** à partir de cet écart.

### c. Le pont vers l'agent IA du joueur : serveur MCP
- La plateforme expose un **serveur MCP** que le joueur branche sur son agent IA local
  (Claude Code / Claude Desktop) depuis son propre ordinateur.
- Via ce MCP, l'agent lit le **résumé chiffré** des combats du joueur — jamais les événements
  bruts du log, jamais les combats d'un autre joueur.
- Il reçoit **en plus** la **doctrine de coaching que nous définissons** côté plateforme : les
  consignes d'analyse qui font que ses conseils suivent notre méthode au lieu de son intuition.
  C'est notre propriété intellectuelle, et c'est l'**admin** qui la rédige et la met à jour.
- Le joueur récupère l'analyse dans son agent, avec ses conseils. Le site les affiche et les garde.
- **Le site ne paie aucune IA** : le raisonnement se fait chez le joueur, avec son abonnement à lui.

### d. La boucle de progression
1. Le joueur envoie ses logs sur un boss donné.
2. Il reçoit l'analyse + les conseils, et il les applique en jeu.
3. Une semaine plus tard, il refait le boss et renvoie ses logs.
4. La plateforme **compare les deux passages** et montre s'il y a progression, ou pas.

C'est cette boucle qui fait la valeur du produit : pas un rapport, une trajectoire.

### e. Le modèle économique
- **5,99 € / mois** : coaching IA illimité.
- **Sans abonnement** : 3 coachings par semaine. Lister ses combats reste gratuit et illimité.
- La comparaison aux meilleurs joueurs est **réservée aux abonnés**, et chacun y branche **son
  propre accès à l'API Warcraft Logs** — le site n'a pas de clé à lui.
- Paiement par carte, via Stripe. L'abonnement à l'assistant IA du joueur n'est pas compris.

### f. Le partage
Depuis la page d'un combat, publier dans un salon Discord choisi son chiffre clé, sa progression
et le dernier conseil de l'assistant. Pas de bot Discord, pas d'autre plateforme.

## 5. Authentification et rôles

Authentification **par utilisateur** et **par rôle**. Deux rôles, pas plus :

- **Joueur** : téléverse ses logs, lit ses analyses, suit sa progression, gère son abonnement et
  son accès API, supprime son compte.
- **Admin** : rédige et met à jour la doctrine de coaching servie via MCP, gère les utilisateurs
  et retire un log abusif.

Conséquence directe : un joueur ne doit jamais voir les logs d'un autre joueur sans autorisation
explicite. L'autorisation est une **règle métier du produit**, pas un réglage d'infrastructure.

## 6. Point de départ

Nouveau développement. La V1 n'a **jamais été développée** : aucun code, aucune donnée à reprendre.
Aucune maquette ni spécification V1 exploitable n'a été retrouvée — on repart propre.

## 7. Contraintes et points durs

**Budget** — hébergement et stockage gratuits ou presque. Aucun coût d'IA supporté par le site.
Construit seul, par un non-développeur avec un agent : la technique doit rester simple à maintenir.

**Les quatre points durs techniques :**

1. **Le volume des combat logs.** Un log de raid WoW pèse de quelques centaines de Mo à **plus
   d'1 Go** de texte. L'upload, le stockage et le parsing sont le cœur technique du produit, pas un
   détail d'implémentation. Sous budget nul, savoir *où* se fait la lecture est la décision
   d'architecture n°1.
2. **La base de référence « meilleur joueur ».** Tranché : les deux sources. L'API Warcraft Logs
   pour les meilleurs de la spé — avec l'accès apporté par chaque abonné, donc pas de quota global
   à saturer — et l'opt-in entre utilisateurs du site, qui devient utile à mesure qu'il y a du monde.
3. **Le périmètre « exactement la même chose que Warcraft Logs ».** Reproduire l'intégralité de ses
   métriques n'est pas un premier périmètre tenable. Ce qu'on garde et ce qu'on laisse est arrêté
   dans le PRD.
4. **Le serveur MCP comme produit.** Ce n'est pas un connecteur annexe : c'est le canal de livraison
   du coaching, et la doctrine qu'il sert est notre propriété intellectuelle. Composant de premier rang.

**Réglementaire** — RGPD : comptes avec e-mail d'utilisateurs européens, droit de suppression du
compte, visibilité des combats par d'autres uniquement sur accord explicite et retirable.
Encaisser de l'argent demande un statut (micro-entreprise par exemple), **pas encore en place** :
l'abonnement ne s'ouvre au public qu'après.

**Données sensibles** — l'accès API Warcraft Logs d'un joueur est conservé par le site sans jamais
être affiché en clair, et supprimé avec le compte.

## 8. Ce qui a été tranché

| Question d'origine | Décision |
|---|---|
| Liste des rôles et de leurs droits | Joueur + Admin. **Pas de rôle coach** |
| Où sont les maquettes / specs V1 ? | Aucune exploitable. On repart propre |
| Source des données de référence | Les deux : API Warcraft Logs (abonnés, accès apporté par le joueur) + opt-in entre utilisateurs |
| Joueur seul, ou aussi guilde / raid leader ? | **Joueur seul.** Gestion de guilde et vue d'équipe hors périmètre |
| Périmètre du premier jet | Arrêté dans `docs/prd.md` — 13 fonctions, hors périmètre exhaustif |
| Quel jeu, quelle extension, quel palier ? | WoW **Retail**. Pas de palier figé : le site annonce le patch couvert et refuse un format non pris en charge |

## 9. Ce qui reste à vérifier

Deux inconnues assumées, inscrites comme telles dans le PRD plutôt que supposées :

1. **L'accès à l'API Warcraft Logs** — sa forme exacte, ses limites d'appels, et ce que ses
   conditions d'utilisation disent d'un usage par un tiers. À vérifier en recherche avant la story
   de comparaison aux meilleurs.
2. **Les frais Stripe** — estimés à ≈ 0,38 € sur 5,99 €, chiffre relevé le 2026-11-27 lors d'un
   cadrage antérieur et non revérifié depuis. À confirmer avant d'ouvrir l'abonnement.

## 10. Ce qui définit le succès

**L'hypothèse à vérifier** : un joueur hors tank qui a reçu un conseil de son assistant IA améliore
son chiffre clé (DPS ou HPS) d'au moins **5 %** sur un essai suivant du même boss et de la même
difficulté, **dans les 30 jours**.

**Le signal** : sur au moins **10 joueurs hors tank** ayant un conseil enregistré sur un premier
essai puis un second essai du même boss et de la même difficulté dans les 30 jours, au moins
**70 %** y arrivent. Les tanks sont exclus : ils n'ont pas de chiffre clé comparable.

**Les testeurs** : recrutés dans ma guilde et sur des serveurs Discord WoW.

**Et le reste** : tout le périmètre « In scope » du PRD livré et fonctionnant en production.
