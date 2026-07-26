# 🎵 Solfège en couleurs

Application web pour apprendre le solfège en associant chaque note à une
couleur : cercle des notes interactif, piano virtuel, cours progressifs avec
quiz, et mode d'entraînement à la lecture de partitions — le tout gamifié
(XP, niveaux, étoiles, badges).

L'application tient dans **un seul fichier** : [`index.html`](index.html)
(HTML + CSS + JavaScript vanilla, aucune dépendance ni build).

## Lancer l'application

Ouvrir `index.html` dans un navigateur suffit. Pour servir en local :

```bash
python3 -m http.server 8000
# puis http://localhost:8000/index.html
```

Le son utilise la Web Audio API : il démarre après le premier clic
(politique d'autoplay des navigateurs).

## Fonctionnalités

| Page | Contenu |
|------|---------|
| **Accueil** | Héros avec bouton « Commencer / Continuer » (reprend à la prochaine leçon), accès rapides, grille des leçons. |
| **Cercle des notes** | Anneau de segments colorés cliquables (7 notes, ou 12 avec dièses) ; le centre affiche la note jouée et sa fréquence. |
| **Piano** | Clavier 2 octaves aux couleurs des notes, jouable à la souris/tactile et au clavier (A S D F G H J K L / W E T Y U O P, Z/X pour l'octave). |
| **Partitions** | Entraînement noté : choix de clé (débloquée par sa leçon), options de partie (objectif de points, vies, portée/roue en couleurs), niveaux par paliers de notes, écrans victoire/défaite. |
| **Cours** | 9 leçons progressives déverrouillées une à une : couleurs des notes, clavier, gamme/octave, portée, clé de Sol, clé de Fa, clé d'Ut, rythme et silences, quiz final. |
| **Progression** | Niveau/XP, galerie de badges, maîtrise par clé, réinitialisation. |

### Gamification

- **XP** : +10 par bonne réponse en leçon, +5 en entraînement, bonus de fin
  de leçon (100 si sans-faute, sinon 50), bonus de victoire en entraînement
  (objectif × 2).
- **Niveaux** : 10 paliers nommés (Débutant → Légende), jauge dans l'en-tête.
- **Étoiles** : 1 à 3 par leçon selon le score (≥ 70 % → 2, 100 % → 3).
- **Badges** : 11 conditions (première leçon, sans-faute, chaque clé, séries
  de 10/25, 100 bonnes réponses, victoire sans couleurs, niveau 5, parcours
  complet) avec notifications toast.

## Architecture du code

Tout le JavaScript vit dans la balise `<script>` d'`index.html`, organisé en
sections commentées (`/* ==== … ==== */`) et documenté en JSDoc :

| Section | Rôle | Points d'entrée |
|---------|------|-----------------|
| Données des notes | Notes, couleurs, conversions, utilitaires | `NOTES`, `noteColor()`, `noteFreq()`, `diatonicIndex()` |
| Audio | Synthèse Web Audio et effets d'interface | `playTone()`, `playSequence()`, `playFx()`, `burstConfetti()` |
| Piano | Clavier interactif + liaison clavier physique | `buildPiano()` |
| Cercle des notes | Anneau SVG de segments cliquables | `buildCircleSVG()` (options `pool`, `neutral`, API `lock/getNode/setCenter`) |
| Portée | Rendu SVG d'une portée avec clé et notes | `buildStaffSVG()`, `CLEF_REF` |
| Progression | Persistance localStorage | `loadProgress()`, `saveProgress()` |
| Gamification | XP, niveaux, badges, toasts, étoiles | `awardXP()`, `checkBadges()`, `levelInfo()` |
| Étapes de leçon | Fabriques d'étapes réutilisables | `infoStep()`, `listenIdentifyStep()`, `pianoFindStep()`, `staffIdentifyStep()`, `multipleChoiceStep()` |
| Leçons | Contenu pédagogique par paliers | `LESSONS`, `SOL_TIERS`/`FA_TIERS`/`UT_TIERS` |
| Moteur de leçon | Déroulé des étapes et récapitulatif | `runSteps()`, `openLesson()` |
| Pages | Rendu de chaque écran | `render*Page()` |
| Routeur | Navigation et restauration de la dernière page | `showPage()` |

### Conventions clés

- **Notes** : identifiées par leur lettre anglaise (`C`–`B`) ; `NOTE_BY_LETTER`
  fait le lien avec le nom français et la couleur. Les dièses n'ont pas de
  couleur propre : `noteColor(lettre, true)` mélange les couleurs voisines.
- **Position sur la portée** : `diatonicIndex(lettre, octave)` (7 positions
  par octave) comparé à la note de référence de la clé (`CLEF_REF`) donne la
  position en demi-interlignes depuis la 1re ligne.
- **Étapes de leçon** : objets `{ quiz: boolean, render(body, next) }` ;
  `render` dessine l'étape et appelle `next(correct)` quand elle est finie.
  `runSteps` ne note que les étapes `quiz: true`.

### Modèle de données (localStorage)

Clé `solfege-progress-v1` :

```js
{
  completed:  { [lessonId]: true },        // leçons terminées
  scores:     { [lessonId]: 0-100 },       // meilleur score par leçon
  bestStreak: { "sol-1": n, ... },         // record de série par clé+niveau
  xp: 0,                                   // XP cumulée
  badges:     { [badgeId]: timestamp },    // badges possédés
  stats:      { correct, answered, hardWin }, // stats globales
  practice:   { target, lives, staffColor, ringColor }, // options d'entraînement
  settings:   { sound: true }              // préférences
}
```

`loadProgress()` fusionne toujours avec les valeurs par défaut : ajouter un
champ ne casse pas les sauvegardes existantes. La clé `solfege-last-page`
mémorise la dernière page visitée.

## Ajouter du contenu

- **Une leçon** : ajouter un objet `{ id, icon, title, summary, steps() }`
  dans `LESSONS` (l'ordre du tableau définit l'ordre de déblocage) et
  composer `steps()` avec les fabriques d'étapes existantes.
- **Un niveau d'entraînement** : ajouter un palier de notes dans
  `SOL_TIERS` / `FA_TIERS` / `UT_TIERS` (format `N(['C4', …])`).
- **Un badge** : ajouter `{ id, icon, name, desc, test(progress) }` dans
  `BADGES` — la condition est réévaluée à chaque `checkBadges()`.

## Tests

Pas de suite automatisée : la vérification se fait par
`node --check` sur le script extrait et un parcours des pages dans un
navigateur (les développements de ce dépôt utilisent Playwright + Chromium
pour des captures et des scénarios de bout en bout).
