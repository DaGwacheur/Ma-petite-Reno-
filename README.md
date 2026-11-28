# Ma petite Réno

Application de suivi de chantier pour la rénovation d'une maison en pierre à Auray (100 m², 3 niveaux).

## Onglets
- **Chantier** : avancement par niveau (coupe de la maison), dépensé / budget, prochaines étapes, alertes (devis velux).
- **Budget** : budget par lot, matériel et main d'œuvre modifiables, vue avec ou sans main d'œuvre.
- **Dépenses** : ajout, filtre par lot, suppression avec annulation.
- **Tâches** : planning par étape (chambres du 1er → électricité → 2e étage → séjour → cuisine), filtres par personne et par pièce.
- **Courses** : matériel à acheter ; « Acheté » ajoute l'achat aux dépenses.

## Mise en ligne avec GitHub Pages
1. Crée un dépôt (ex. `ma-petite-reno`) et importe le contenu du zip à la racine.
2. Dans **Settings → Pages**, choisis *Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. L'appli sera disponible à `https://<ton-compte>.github.io/ma-petite-reno/`.

## Sauvegarde des données
- Sur GitHub Pages, les modifications sont enregistrées **dans le navigateur de l'appareil** (localStorage) : elles ne se partagent pas entre téléphone et ordinateur, et sont perdues si tu vides les données du navigateur.
- Les données de départ sont dans le bloc `<script type="application/json" id="data">` de `index.html` : modifie-le pour mettre à jour la version de référence.
- Dans la version hébergée sur Claude, les modifications sont enregistrées dans l'artifact et visibles sur tous tes appareils.

Fichier unique, sans dépendance (polices Google Fonts chargées en ligne).
