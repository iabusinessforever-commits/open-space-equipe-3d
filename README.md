# Open Space 3D · L'Équipe (v2)

Scène 3D interactive en **Three.js** (WebGL) façon Sims avec les 14 coéquipiers et leurs portraits.

## Nouveautés v2

- **Vrais portraits des 14 membres** : médaillon circulaire flottant au-dessus de chaque personnage, portrait dans la fiche et la liste, et modélisation 3D fidèle (coiffures, lunettes, accessoires, halo & ailes de Lucifer).
- **Avatar jouable « Toi »** : personnage décontracté avec losange Sims émeraude, joystick tactile (bas-gauche) + clavier ZQSD/WASD/Flèches, collisions propres, possibilité de s'asseoir sur le canapé et bulles d'accueil automatiques à l'approche.
- **Équipe vivante** : ronde de sécurité de Lucifer, Jade au code sur son double écran, répétition de Salomé & Margot au coin ampli (notes flottantes), Mélodie à l'atelier créatif, et bulles de dialogue spontanées.
- **5 objets interactifs** : Guitare (accord 432 Hz en Web Audio + ondes dorées), Machine à café (volutes de vapeur), Écran mural Sonar 85 (3 tableaux de bord animés), Baie vitrée (zoom Amas des Pléiades) et Canapé.
- **Météo & lumière dynamique** : Matin / Coucher de soleil / Nuit étoilée, option Pluie douce sur la baie vitrée et allumage automatique des lampes et appliques.
- **Ambiance sonore 432 Hz** (coupée par défaut) : 100 % Web Audio API, boucle guitare/lo-fi accordée à La4 = 432 Hz + pluie douce.
- **Caméras cinéma** : Libre (Orbite), Suivre mon avatar, Visite guidée en boucle et Vue « Dans les yeux de… » (1re personne).

## Technique

- Three.js 0.170.0 en module ES (importmap), zéro build, 100 % statique.
- Portraits optimisés en JPEG 160×160 sans métadonnées EXIF (`avatars/avatars.js`).
