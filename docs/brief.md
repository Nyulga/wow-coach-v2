# Brief projet — Wow Coach V2

> Document de travail. Statut : **v0.1 — à valider**
> Dernière mise à jour : 2026-11-30

## 1. L'idée en une phrase

Un Warcraft Logs refait à neuf — upload et analyse de combat logs World of Warcraft —
avec par-dessus une couche de **coaching de joueur** : comparaison aux meilleurs,
conseils actionnables, et mesure de la progression dans le temps.

## 2. Le problème

Warcraft Logs dit **ce qui s'est passé** mais pas **quoi faire pour progresser**.
Le joueur lit des tableaux de chiffres et doit en déduire seul ses axes de travail.
Il n'a aucun suivi de sa propre évolution d'une semaine à l'autre.

## 3. Pour qui

Le joueur de WoW qui veut progresser sur son personnage (DPS, heal, tank) et
qui accepte de téléverser ses logs de combat pour se faire analyser.

> ⚠️ À trancher : joueur individuel uniquement, ou aussi le raid leader / la guilde
> qui veut une vue d'équipe ? Voir §8.

## 4. Ce que fait le produit

### a. Le socle : un Warcraft Logs
- Upload des combat logs directement sur la plateforme.
- Parsing et calcul des statistiques de combat.
- Interface de consultation — **refaite, c'est un axe de différenciation assumé**.

### b. Le plus : le coaching
- **Comparatif statistique** du joueur par rapport aux meilleurs joueurs
  (même classe, même spé, même boss, même difficulté).
- Génération de **conseils** à partir de cet écart.

### c. Le pont vers l'agent IA du joueur : serveur MCP
- La plateforme expose un **serveur MCP** que le joueur branche sur son agent IA local
  (Claude Code / Claude Desktop) depuis son propre ordinateur.
- Via ce MCP, la plateforme envoie à l'agent des **skills que nous définissons**
  côté plateforme.
- Ces skills **affinent les conseils** : l'agent ne raisonne pas dans le vide, il
  applique notre doctrine de coaching.
- Le joueur récupère l'analyse dans son agent, avec ses conseils.

### d. La boucle de progression
1. Le joueur envoie ses logs sur un boss donné.
2. Il reçoit l'analyse + les conseils, et il les applique en jeu.
3. Une semaine plus tard, il refait le boss et renvoie ses logs.
4. La plateforme **compare les deux passages** et montre s'il y a progression, ou pas.

C'est cette boucle qui fait la valeur du produit : pas un rapport, une trajectoire.

## 5. Authentification et rôles

Authentification **par utilisateur** (chaque joueur a son compte) et **par rôle** :
les droits dépendent du rôle porté, pas seulement de l'identité.

Rôles pressentis — à confirmer :
- **Joueur** : téléverse ses logs, lit ses analyses, suit sa progression.
- **Coach** : accède aux logs et analyses des joueurs qu'il suit.
- **Admin** : définit les skills envoyées via MCP, gère la plateforme.

Conséquence directe : un joueur ne doit jamais voir les logs d'un autre joueur sans
autorisation explicite. L'autorisation est donc une règle métier du produit, pas un
réglage d'infrastructure.

## 6. Point de départ

Nouveau développement. La V1 n'a **jamais été développée** : il existe des maquettes,
notes ou spécifications, mais aucun code et aucune donnée à reprendre.

> ⚠️ Emplacement des maquettes / specs V1 : **non communiqué**. Voir §8.

## 7. Contraintes et points durs identifiés

Rien n'a été imposé côté stack ou délai. En revanche, quatre points durs
techniques ressortent de l'idée elle-même :

1. **Le volume des combat logs.** Un log de raid WoW se compte en centaines de Mo
   de texte. L'upload, le stockage et le parsing sont le cœur technique du produit,
   pas un détail d'implémentation.
2. **La base de référence « meilleur joueur ».** Comparer suppose d'avoir à qui
   comparer. Soit on agrège nos propres uploads — et le produit est inutile au
   lancement, personne n'étant encore dessus — soit on s'appuie sur une source
   externe (API Warcraft Logs, API Blizzard). Choix structurant, à trancher tôt.
3. **Le périmètre « exactement la même chose que Warcraft Logs ».** Warcraft Logs
   représente des années de travail sur le parsing seul. Reproduire l'intégralité
   de ses métriques n'est pas un premier périmètre tenable.
4. **Le serveur MCP comme produit.** Le MCP n'est pas un connecteur annexe : c'est
   le canal de livraison du coaching, et les skills sont notre propriété
   intellectuelle. Il mérite d'être traité comme un composant de premier rang.

## 8. Questions ouvertes

| # | Question | Pourquoi ça bloque |
|---|---|---|
| 1 | Liste exacte des rôles et de leurs droits (§5) | Détermine le modèle d'autorisation |
| 2 | Où sont les maquettes / specs de la V1 ? | À lire avant tout cadrage de périmètre |
| 3 | Source des données de référence : nos uploads, ou API externe ? | Décision d'architecture structurante |
| 4 | Joueur seul, ou aussi guilde / raid leader ? | Change le modèle de données et les écrans |
| 5 | Périmètre du premier jet : quelles métriques, combien de classes, combien de boss ? | « Tout Warcraft Logs » n'est pas un périmètre |
| 6 | Quel jeu, quelle extension, quel palier de raid au départ ? | Le format des logs et les références en dépendent |

## 9. Ce qui définit le succès

_Non défini. À remplir — c'est ce qui permettra de dire si la V2 a marché._
