# Opéron

Tableau de bord annuel autonome en un seul fichier HTML (`index.html`) : 23 projets suivis avec leurs échéances, carte plasmidique de l'année, agenda (import/export `.ics`), habitudes, suivi du débit de parole, simulateur de budget et repérages.

## Fonctionnement et confidentialité

- **Aucune dépendance externe** : tout (HTML, CSS, police Figtree et JavaScript) est embarqué dans `index.html`, consultable hors ligne.
- **Données strictement locales** : tes coches, notes, mesures, chiffres de budget et réglages sont enregistrés uniquement dans le `localStorage` de ton navigateur (clé `operon:etat:v1`), jamais dans ce dépôt.
- **Passage d'un appareil à l'autre** : utilise **Réglages → Sauvegarde → Exporter / Importer** pour transférer ton fichier JSON entre ton PC et ton téléphone. Le fichier `.gitignore` bloque l'ajout accidentel des sauvegardes JSON, fichiers `.ics` et PDF dans Git.
