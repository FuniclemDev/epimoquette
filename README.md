# EpiMoquette — jeu web de game jam (Epitech × e-artsup, gagnant)

> **EN** — Web game built over a weekend (7–8 Feb. 2025) at the Epitech × e-artsup game jam, **won by our team**.
> An art gallery of optical illusions, a magician tycoon, and a secret passage that turns the visit into a
> nightmare: jumpscare, a 30-second survival room, white and red rooms, a video ending. React, TypeScript, Vite,
> Material UI.

![La galerie et ses illusions d'optique](media/gallery.gif)

**EpiMoquette** est le jeu web que nous avons réalisé en un week-end, les 7 et 8 février 2025, pendant la game
jam organisée par Epitech et e-artsup. **Notre équipe l'a remportée.** Le joueur entre dans une galerie d'art :
trois tableaux au mur, chacun ouvrant une salle d'illusions d'optique. Mais à force de revenir, un trou apparaît
dans le mur, et la visite tourne au cauchemar.

🎬 Vidéo de jeu : [media/gameplay.mp4](media/gameplay.mp4)

| La galerie | Images bistables |
| --- | --- |
| ![Le mur de la galerie et ses trois tableaux](media/landing.jpg) | ![Une image bistable dans son cadre](media/gallery-bistable.jpg) |
| **Images cachées** | **Illusions de mouvement** |
| ![Un paysage généré par IA qui cache une forme](media/gallery-hugging.jpg) | ![Une illusion de mouvement](media/gallery-motion.jpg) |
| **Tycoon de magicien** | **La salle cachée** |
| ![Tours de magie, expérience et monnaie](media/tycoon.jpg) | ![30 secondes pour esquiver les ennemis](media/survival.jpg) |
| **Salle blanche** | **Salle rouge** |
| ![La salle blanche : trouver le bon endroit](media/white.jpg) | ![La salle rouge](media/red.jpg) |

## Le jeu

- **La galerie** : trois tableaux ouvrent chacun une salle, avec un carrousel d'œuvres encadrées que l'on fait
  défiler avec des flèches : images bistables (deux lectures possibles d'un même dessin), paysages
  générés par IA qui cachent une forme, et illusions de mouvement.
- **Le tycoon de magicien** (bouton *Tycoon* de la barre de navigation) : cinq tours de magie qui rapportent de
  l'expérience et de l'argent à chaque recharge, des améliorations à acheter, et un titre qui change avec la
  progression.
- **Le chemin caché** : après quelques visites, un trou s'ouvre dans le mur de la galerie. Derrière, une vidéo
  de jumpscare, puis une salle de survie de 30 secondes où il faut esquiver à la souris les ennemis qui arrivent
  des bords (un contact, et tout recommence).
- **La suite** : une salle blanche où il faut trouver l'endroit qui mène plus loin (le reste du mur répond par
  un son d'erreur), une salle rouge, puis une fin en vidéo. La musique d'ambiance change selon les salles.

![La salle de survie](media/survival.gif)

## Technique

- React 19, TypeScript et Vite ; Material UI pour l'interface, React Router pour passer d'une salle à l'autre.
- Progression gardée dans le navigateur (`localStorage`) : le nombre de visites fait apparaître le passage
  secret, et la découverte de la salle cachée est mémorisée.
- Salle de survie : une petite boucle de jeu en `requestAnimationFrame` (apparition des ennemis sur les bords,
  déplacement, collisions avec le curseur) et un compte à rebours.
- Musique de fond partagée par toutes les pages (contexte React), coupée pendant le jumpscare puis relancée.

Installation : [docs/INSTALL.md](docs/INSTALL.md)

## Mon rôle

Projet d'équipe de game jam avec Brice Laurent, Jason Koenig, Julien Dufaur, Nahim Kandari et Noé Carabin.
J'ai fait **la galerie** :

- le composant de carrousel et la mise en scène des tableaux dans leur cadre ;
- les flèches gauche et droite pour passer d'une œuvre à l'autre ;
- les trois salles d'illusions (images bistables, images cachées, illusions de mouvement) ;
- la barre de navigation présente sur toutes les pages, avec son bouton d'accueil.

Mes coéquipiers ont fait le mur d'accueil et ses tableaux (Julien, Nahim, Brice), le tycoon (Jason, Noé), le
chemin caché : jumpscare, survie, salles blanche et rouge, fin (Julien, Nahim), et la musique (Nahim).

---
Clément Dorge · [clementdorge.com](https://clementdorge.com/fr/projets/epimoquette/) · Epitech Strasbourg
