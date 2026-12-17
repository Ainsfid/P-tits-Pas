# Feuille de Route (Roadmap) — P’tits Pas

## Phase 1 : Socle Technique & Interface (Fondations)

* \[ \] Initialiser le projet **React + Vite + TypeScript** et configurer **Tailwind CSS** (ou styles dédiés) avec orientation paysage.
* \[ \] Mettre en place le thème visuel enfant (couleurs douces, contrastes clairs, typographie lisible, boutons ≥ `64x64 px`).
* \[ \] Créer l'écran d'accueil avec le sélecteur **PS / MS / GS** et les **6 cartes modules**.
* \[ \] Implémenter le **Coin Parents** protégé (maintien 3 s ou calcul simple).
* \[ \] Configurer **IndexedDB (Dexie.js)** pour sauvegarder les étoiles, la progression et les réglages.
* \[ \] Créer le service **Audio offline** avec file d'attente sans chevauchement et bouton *Réécouter*.

**Critère de validation** : Navigation fluide entre l'accueil, les 6 écrans vides et le Coin Parents, avec persistance après rechargement.

---

## Phase 2 : Moteurs Principaux & MVP Jouable

* \[ \] Développer `TapQuizEngine` (comptage & lecture de base).
* \[ \] Développer `DragDropEngine` (groupage par couleur/forme & encastrements).
* \[ \] Développer `TraceCanvasEngine` (tracés guidés au doigt + tolérance large + particules).
* \[ \] Intégrer **1 activité jouable par niveau (`PS`, `MS`, `GS`)** sur **Comptage**, **Groupage** et **Dessin**.
* \[ \] Configurer **Capacitor** et générer un premier **APK de test Android**.

**Critère de validation** : Un APK installable et jouable hors-ligne sur un téléphone/tablette Android avec retour tactile fluide.

---

## Phase 3 : Langage & Raisonnement (Complétion des 6 Modules)

* \[ \] Développer `SequenceEngine` (algorithmes logiques, syllabes, chronologie).
* \[ \] Développer `MemoryEngine` (paires) et `FreePlayEngine` (coloriage, dessin libre, sauvegarde locale).
* \[ \] Intégrer les activités **PS / MS / GS** pour :
  * **Lecture** (imagiers, lettres capitales, script/cursive, phonologie).
  * **Dictée** (reconstitution avec modèle, lettres audio, syllabes et mots courts).
  * **Logique** (puzzles progressifs, suites logiques, quadrillages, symétrie).
* \[ \] Compléter le système de récompenses (étoiles, animations de fin de manche).

**Critère de validation** : Les 6 modules sont fonctionnels sur les 3 sections (`PS`, `MS`, `GS`).

---

## Phase 4 : Contenu, Audio & Assurance Qualité (QA)

* \[ \] Enrichir la base de fichiers JSON (variété des exercices sur chaque module et section).
* \[ \] Finaliser/enregistrer l'ensemble des voix de consigne et des effets sonores doux (`.mp3` / `.ogg` compressés pour limiter la taille de l'APK).
* \[ \] Optimiser les performances et la mémoire (Canvas, preload sélectif des assets, gestion des écrans de petite taille).
* \[ \] Réaliser des tests réels sur appareils Android avec des enfants de 2 à 6 ans pour ajuster la tolérance tactile et la clarté des consignes.
* \[ \] Préparer la fiche Play Store (icône, captures d'écran, politique de confidentialité zéro collecte de données).

**Critère de validation** : Version stable `1.0.0`, 100 % hors-ligne, fluide et validée en conditions réelles.