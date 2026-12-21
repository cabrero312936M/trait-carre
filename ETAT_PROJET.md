# Trait & Carré — État du projet

> Fichier de reprise de session. Dernière mise à jour : 21 décembre 2026.

Jeu pour iPad créé le 21/12/2026, même technique que Solitaire breton : un seul `index.html`
(canvas + JS, sans dépendance), `sw.js` pour le hors-ligne, `manifest.webmanifest` pour l'écran d'accueil.
Dépôt git public **`cabrero312936M/trait-carre`** (créé par David le 21/12, premier push `b4e331a`).
Identité git locale `cabrero312936M <364541946+cabrero312936M@users.noreply.github.com>` ; pousser avec
`git -C C:\Users\david\Documents\Dev\trait-carre push` depuis le panneau Terminal.
**En ligne depuis le 21/12/2026 : https://cabrero312936M.github.io/trait-carre/** (GitHub Pages, `main`, racine). **Bumper `VERSION` dans `sw.js` à chaque push.**

## Concept (demandé par David)
Retrouver l'ambiance de sa première console de salon : **noir et blanc**, balle **carrée**,
raquettes en **trait**, **bruitages d'époque**, 1 ou 2 joueurs. Trois jeux dans le même programme :
- **Tennis** : un trait de chaque côté, filet en pointillé, gros chiffres en haut. Premier à 11.
- **Hockey** : chaque joueur a un **gardien et un avant** qui bougent ensemble ; cages au milieu des
  murs du fond (la balle rebondit ailleurs). Premier à 7 buts.
- **Casse-brique** : 6 rangées × 14 briques (1, 3, 5 points selon la hauteur), 3 balles.
  La balle accélère (4e et 12e touche, rangées du haut) ; la raquette **rétrécit** quand la balle
  touche le fond. Mur fini → nouveau mur. À deux : **chacun son tour**, chacun son mur. Record gardé.

Noms et graphismes originaux (pas de copie d'un jeu existant) ; le style « années 70 » est générique.

## Commandes
- iPad posé en **paysage** (en portrait : message « Tourne l'iPad »).
- Le doigt donne une **position absolue** comme les molettes d'époque : on glisse n'importe où.
  À 2 joueurs (tennis/hockey) : **moitié gauche = joueur 1, moitié droite = joueur 2**.
- Pause : petit « II » en haut au centre. Le jeu se met en pause si on quitte l'appli.
- Clavier pour tester sur PC : Z/W-S (J1), flèches (J2 ou J1 en solo), ←/→ ou Q/D (casse-brique),
  Échap/P pause, Entrée/Espace jouer.

## Options (menu, gardées dans localStorage `trait-carre-options`)
Jeu · 1/2 joueurs · Ordinateur facile/moyen/fort (solo tennis/hockey) · Vitesse lente/rapide ·
Son oui/non · Écran « Télé » (lignes de balayage + halo, par défaut) ou « Net ».
Records casse-brique par vitesse dans `trait-carre-records`.

## Technique
- Grille logique de **150 unités de haut**, largeur selon l'écran (au moins 200 : sur écran presque carré,
  bandes noires en haut et en bas, décalage `OY`) ; tout est agrandi → gros pixels.
  `R()` cale les objets sur la grille (mouvement qui « saute » comme à l'époque), `P()` pour texte/briques.
- Police 3×5 maison (`FONT`), accents retirés automatiquement. Le « & » rendait mal → titre « TRAIT ET CARRE ».
- Physique à pas fixe 1/240 s. Rebond raquette en 7 zones d'angle, accélération à chaque touche.
- IA : prédiction du point d'impact avec rebonds, temps de réaction + erreur selon le niveau.
- Sons : WebAudio, ondes carrées courtes (raquette 490 Hz, mur 245 Hz, point 122 Hz grave).
  Sur iPad, le son ne démarre qu'après le premier toucher (règle Safari) ; vérifier le volume.
- Le panneau navigateur de l'app Claude refuse tout service worker (même celui de Solitaire) : ne pas
  prendre cette erreur console pour un bug.
- `g.balle` exposé sur chaque jeu : sert aux tests automatiques (robot) dans la console.
- Icône : `outils/icone.svg` → `powershell -ExecutionPolicy Bypass -File outils\faire_icones.ps1`.

## Lancer
- Launcher : carte « Trait & Carré » (`python -m http.server 8800`), http://localhost:8800/
  (relancer `python app.py` du launcher pour voir la carte).
- iPad sur le WiFi : http://<IP du PC>:8800/ (`ipconfig`). Le mode hors-ligne et « Sur l'écran
  d'accueil » plein écran ne marchent vraiment qu'en HTTPS (GitHub Pages).
- Aperçu Claude : entrée `trait-carre` dans `launcher/.claude/launch.json`.

## Vérifié (21/12)
Menu en 1180×820 et 1024×768, les 3 jeux affichés, aucune erreur console. Parties simulées en accéléré
(6 combinaisons jeu × joueurs, puis robot contre l'ordinateur aux 3 niveaux, casse-brique 150 s) :
scores, fins de partie, briques, raquette qui rétrécit OK.
**Testé sur l'iPad par David le 21/12/2026 (version en ligne) : ça marche.**

## Pistes / questions ouvertes
- Retours de jeu à recueillir : réglage de la difficulté de l'ordinateur, taille des raquettes, volume des bips.
- Idées : variante « squash » (mur unique, 2 joueurs en alternance), raquettes petites/grandes.
