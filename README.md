# Opéron

Tableau de bord annuel autonome et application mobile installable (PWA) : 23 projets suivis avec leurs échéances, carte plasmidique de l'année, agenda (import/export `.ics`), habitudes, suivi du débit de parole, simulateur de budget et repérages.

## Structure du projet

- `index.html` : application complète autonome (HTML, design system *UI/UX Pro Max* clair/sombre, police Figtree embarquée, données et moteur JavaScript).
- `manifest.webmanifest` : manifeste Web App (`display: standalone`, raccourcis rapides Android, couleurs système, icônes standard et `maskable`).
- `sw.js` : Service Worker hors ligne (mise en cache instantanée de l'application et des icônes pour ouverture sans réseau).
- `icons/` : icônes haute définition (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`, `icon.svg`).

## Installer comme vraie application sur téléphone (dépôt GitHub privé)

Sur GitHub Free, passer un dépôt en **privé** désactive automatiquement GitHub Pages, alors qu'Android (Chrome) exige une adresse **HTTPS** pour compiler et installer une vraie application native (WebAPK) dans ton tiroir d'applications. Deux options gratuites permettent de garder ce dépôt **100 % privé** tout en installant l'application sur téléphone :

1. **Cloudflare Pages ou Vercel (recommandé, gratuit, 1 minute)** : connecte ton compte GitHub sur [Vercel](https://vercel.com) ou [Cloudflare Pages](https://pages.cloudflare.com) et sélectionne le dépôt privé `gladjne/operon` (aucun outil de build requis, dossier racine `/`). Tu obtiens une URL HTTPS privée/non indexée qui se met à jour à chaque `git push` et affiche immédiatement le bouton **Installer** sur Android.
2. **GitHub Student Developer Pack (gratuit avec `@etu.unilim.fr`)** : active ton statut étudiant sur [GitHub Education](https://education.github.com/pack) pour débloquer **GitHub Pro** gratuitement, ce qui réactive GitHub Pages même sur tes dépôts privés.

## Confidentialité des données

- **Données strictement locales** : tes coches, notes, mesures de débit, chiffres de budget et réglages sont enregistrés uniquement dans le `localStorage` de ton appareil (clé `operon:etat:v1`), jamais envoyés sur un serveur tiers ni stockés dans ce dépôt.
- **Passage d'un appareil à l'autre** : utilise **Réglages → Sauvegarde → Exporter / Importer** pour transférer ton fichier JSON entre ton PC et ton téléphone. Le fichier `.gitignore` bloque l'ajout accidentel des sauvegardes JSON, fichiers `.ics` et PDF dans Git.
