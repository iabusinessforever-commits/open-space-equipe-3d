# Open Space 3D · L'Équipe

Scène 3D interactive en **Three.js** (WebGL) : un open space stylisé avec les 14 coéquipiers.

## Commandes

- **iPhone / tactile** : 1 doigt pour tourner, 2 doigts pour zoomer et déplacer, toucher un personnage pour le rencontrer.
- **PC** : glisser pour tourner, molette pour zoomer, clic droit pour déplacer, clic sur un personnage.
- **Déplacement libre** : croix directionnelle à l'écran, ou clavier ZQSD / WASD / flèches.
- **Zones** : Vue globale, Pilotage, Sonar 85, Musique, Salon, Atelier.
- **Ambiance** : bouton Jour / Soirée.
- **Liste des 14** : accès direct à chaque coéquipier.

## Technique

- Three.js 0.170.0 chargé en module ES depuis unpkg (importmap), aucun build nécessaire.
- `WebGLRenderer` avec anticrénelage, ombres douces (PCFSoftShadowMap) et tone mapping ACES Filmic.
- Page statique : il suffit de servir `index.html`.

## Mise en ligne

GitHub Pages : Settings → Pages → Source « Deploy from a branch » → Branch `main`, dossier `/ (root)` → Save.
