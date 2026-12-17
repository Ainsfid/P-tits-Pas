# Spécifications Techniques & Pédagogiques — P’tits Pas

## 1. Vision & Principes Fondamentaux

* **Nom de l'application** : P’tits Pas
* **Cible** : Enfants de **2 à 6 ans** (Petite Section, Moyenne Section, Grande Section) et leurs parents/enseignants.
* **Objectif** : Couvrir l'ensemble du programme de maternelle à travers **6 modules** progressifs : **Lecture, Dictée, Groupage, Comptage, Logique, Dessin**.
* **Contraintes non négociables** :
  * **100 % hors-ligne** après installation (aucune dépendance réseau pour jouer).
  * **Zéro publicité**, aucun achat intégré accessible dans l'espace enfant.
  * **Zéro texte obligatoire** pour l'enfant : consignes audio automatiques + bouton *Réécouter* (icône haut-parleur).
  * **Bienveillance pédagogique** : aucune sanction ni « Perdu ! ». Les erreurs provoquent un retour doux de l'élément et un indice visuel après 2 essais.
  * **Ergonomie tactile adaptée** : zones cliquables ≥ `64x64 px` (`80x80 px` recommandé en PS), gestion `Pointer Events` avec filtrage des appuis multiples parasites.

---

## 2. Stack & Architecture Technique

* **Socle applicatif** : React + Vite + TypeScript (architecture pilotée par les données / *Data-Driven*).
* **Rendu des jeux** :
  * **HTML5 Canvas** : graphisme, pré-écriture, tracés de lettres/chiffres, coloriage et dessin libre.
  * **SVG + Pointer Events** : glisser-déposer (`Drag & Drop`), encastrements, puzzles, tableaux et suites logiques.
* **Audio** : fichiers locaux `.mp3` / `.ogg` avec gestionnaire de file d'attente (empêche la superposition de deux voix).
* **Stockage local** : **IndexedDB (via Dexie.js)** pour sauvegarder :
  * la section active (`PS`, `MS`, `GS`),
  * les étoiles et la progression par activité,
  * les réglages du Coin Parents (volume voix/musique, verrouillage de niveau, réinitialisation).
* **Packaging Android** : **Capacitor** pour générer l'APK/AAB, activer le plein écran immersif, verrouiller l'orientation (paysage conseillé) et intercepter le bouton *Retour* Android.

---

## 3. Navigation & Parcours Utilisateur

### Écran d'accueil (Hub)

* **Barre supérieure** :
  * Sélecteur de section : `PS`, `MS`, `GS`.
  * Accès **Coin Parents** protégé (maintien 3 secondes ou calcul simple pour adulte).
* **Grille centrale des 6 modules** (grosses cartes illustrées avec jauge d'étoiles) :
  1. `Lecture`
  2. `Dictée`
  3. `Groupage`
  4. `Comptage`
  5. `Logique`
  6. `Dessin`

### Boucle d'une activité

1. Ouverture du mini-jeu → lecture vocale automatique de la consigne.
2. Interactions libres avec retour visuel/sonore immédiat.
3. Fin de manche (3 à 5 défis réussis) → animation de célébration, attribution des étoiles, choix **Rejouer** / **Suivant** / **Accueil**.

---

## 4. Référentiel Pédagogique par Module

### 4.1 Lecture

* **PS** : Imagier sonore (animaux, fruits, quotidien), retrouver une image nommée à l'oral, paires d'images identiques.
* **MS** : Reconnaissance des lettres capitales (`A–Z`), comptage des **syllabes orales**.
* **GS** : Correspondance **Capitale ↔ Script ↔ Cursive**, rimes, son d'attaque, lecture de syllabes simples (`BA`, `MA`, `LI`) et mots courts.

### 4.2 Dictée (Encodage guidé)

* **PS** : Reconstitution d'un mot très court / prénom avec **modèle visible** par glisser-déposer.
* **MS** : Identification auditive d'une lettre ou d'un son, recomposition de mots familiers avec aide réduite.
* **GS** : Dictée de syllabes simples et de mots courts phonétiques (`LUNE`, `SOL`, `MOTO`, `PAPA`, `BOL`).

### 4.3 Groupage (Tri & Classification)

* **PS** : Tri par couleur ou par forme simple (rond, carré, triangle).
* **MS** : Tri par taille (petit, moyen, grand) et par catégorie (fruits, animaux, vêtements, véhicules), vivant / objet.
* **GS** : Tableaux à double entrée (forme × couleur), tri multi-critères, notions *flotte / coule* et habitats.

### 4.4 Comptage (Nombres & Pré-calcul)

* **PS** : Dénombrer de **1 à 3** avec comptage vocal au toucher, comparer *beaucoup / un peu*.
* **MS** : Dénombrer de **1 à 6**, associer **quantité ↔ doigts ↔ dé ↔ chiffre**, comparer *plus / moins / autant*.
* **GS** : Dénombrer de **1 à 10+** (jusqu'à 20), ordonner la suite numérique, décomposition de nombres, petites additions/soustractions imagées.

### 4.5 Logique (Raisonnement, Espace & Temps)

* **PS** : Encastrements, puzzles 2–4 pièces, algorithmes à 2 éléments (`A-B-A-B-?`), *dedans / dehors*, *sur / sous*.
* **MS** : Puzzles 4–6 pièces, séquences chronologiques (3 images), algorithmes à 3 éléments, Memory, labyrinthes simples, *devant / derrière*.
* **GS** : Puzzles 6–9+ pièces, symétrie simple, repérage sur quadrillage, *gauche / droite*, suites logiques complexes.

### 4.6 Dessin (Graphisme, Pré-écriture & Créativité)

* **PS** : Coloriage libre (zones larges), tampons, tracés guidés (vertical, horizontal, points).
* **MS** : Ronds (sens anti-horaire), croix, obliques, ponts, vagues, tracé guidé des lettres capitales simples.
* **GS** : Boucles, spirales, créneaux, chiffres `0–9`, initiation aux lettres cursives, atelier dessin libre (mélange de couleurs primaires, sauvegarde locale).

---

## 5. Moteurs Génériques & Contrat JSON

Plutôt que de coder un écran unique par exercice, l'application s'appuie sur **6 moteurs génériques** :

1. `DragDropEngine` (groupage, encastrements, puzzles, tableaux à double entrée, dictée)
2. `TraceCanvasEngine` (graphisme, lettres, chiffres)
3. `TapQuizEngine` (lecture, phonologie, comparaisons, comptage)
4. `SequenceEngine` (algorithmes logiques, ordre chronologique, syllabes)
5. `MemoryEngine` (paires)
6. `FreePlayEngine` (dessin libre, coloriage)

### Exemple de schéma JSON d'activité

```json
{
  "id": "comptage_ms_01",
  "module": "comptage",
  "section": "MS",
  "engine": "tap_count",
  "audioPromptKey": "prompt_count_apples_4",
  "config": {
    "targetCount": 4,
    "itemAsset": "apple",
    "distractorMax": 7,
    "showCounterVoice": true
  },
  "rewardStars": 1
}
```

---

## 6. Structure de Dépôt Recommandée

```text
ptits-pas/
├── specs.md
├── roadmap.md
├── src/
│   ├── app/          # Routing, thème, gestionnaire audio, Dexie.js
│   ├── modules/      # lecture, dictee, groupage, comptage, logique, dessin
│   ├── engines/      # Moteurs réutilisables (DragDrop, Trace, Quiz, Sequence, Memory, FreePlay)
│   ├── data/         # Fichiers JSON par niveau (ps/, ms/, gs/)
│   └── components/   # Boutons larges, étoiles, modal Coin Parents
└── android/          # Projet Capacitor (build APK/AAB)
```