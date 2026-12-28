# Open Space 3D · Chalet de l'Équipe (v3)

Scène 3D interactive en **Three.js** (WebGL) dans un chalet tout en bois avec cheminée animée, 14 coéquipiers et tableau de missions.

## Nouveautés v3

- **Décor Chalet tout en bois** : murs en madriers bois chaud (texture procédurale avec veines, nœuds et joints), poutres apparentes, parquet chaleureux, encadrement bois massif autour de la baie vitrée des Pléiades et mobilier bois/cuir.
- **Cheminée en pierre interactive** : foyer ouvert au cœur du salon, bûches, flammes 3D animées multi-couches, braises & étincelles, éclairage chaud vacillant — un clic/tap attise le feu et lance un crépitement.
- **Déplacement fluide en zoom (iPhone & PC)** : joystick tactile et clavier ZQSD/WASD/Flèches alignés sur la direction réelle de la caméra, `OrbitControls` assouplis, suivi libre de l'avatar et bouton rapide **🎯 Recentrer**.
- **Audio 432 Hz + Cheminée corrigé pour Safari iOS** : déverrouillage synchrone Web Audio + `<audio>` silencieux WAV, accord de confirmation 432 Hz immédiat, volume renforcé et crépitement doux de cheminée.
- **Tableau de missions** : tableau en bois cliquable dans le chalet + panneau `📋 Missions` sauvegardé en `localStorage` avec copie en 1 tap (`@Membre — …`) et bouton **Confier une mission** dans chaque fiche.

## Technique

- Three.js 0.170.0 en module ES (importmap), zéro build, 100 % statique.
- Portraits optimisés en JPEG 160×160 sans métadonnées EXIF (`avatars/avatars.js`).
