# Installer et lancer EpiMoquette

Testé sur Fedora 39 avec Node.js 22. Fonctionne de la même façon sur macOS et Windows.

```sh
sudo dnf install nodejs git        # Node.js 18 ou plus récent
git clone git@github.com:FuniclemDev/epimoquette-source.git
cd epimoquette-source
npm install
npm run dev
```

Ouvrir ensuite l'adresse affichée (http://localhost:5173 par défaut).

- **Lancer avec `npm run dev`** : le jeu a été écrit pendant la game jam pour le serveur de développement de Vite.
  Les images et les sons sont appelés par leur chemin dans `src/assets/`, qui n'existe que dans ce mode ;
  `npm run build` échoue aussi sur des imports inutilisés que TypeScript refuse.
- **Le son** démarre au premier clic (règle des navigateurs). Le bouton bleu en bas à droite coupe la musique.
- **Le passage secret** apparaît après trois visites des salles de la galerie. Pour le revoir depuis le début,
  vider le stockage du site (`localStorage`) dans les outils du navigateur.
- **La salle de survie** se joue à la souris : rester loin du centre, d'où les ennemis visent.
