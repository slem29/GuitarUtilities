# Guitare – accordeur, accords et transposition

Application web en un seul fichier : `index.html`.

## Onglets
- **Accordeur** : écoute la corde au micro (aiguille en cents, ±5 c = juste), notes de référence, 7 accordages, diapason La réglable.
- **Accords** : toutes les notes d'un accord sur un manche vertical (cases 0 à 15), couleurs par rôle (fondamentale, tierce, quinte, extension), affichage notes ou intervalles, zones du manche.
- **Transposer** : grille d'accords à cocher, écart de −11 à +11 demi-tons, dièses ou bémols, conseil de capodastre, copie de la grille.

## Utilisation
- Ouvrir `index.html` dans Chrome ou Safari. Le micro ne fonctionne pas dans l'app Claude.
- Le micro exige une adresse https : voir « Installation sur Android » ci-dessous.
- Application en ligne (à installer sur le téléphone) : https://slem29.github.io/GuitarUtilities/

## Accès direct aux onglets
`index.html#accordeur`, `index.html#accords`, `index.html#transposer`

## Installation sur Android (Samsung S10e)
1. Mettre le dossier en ligne en https (ex. GitHub Pages).
2. Ouvrir l'adresse dans Chrome, puis menu ⋮ > « Installer l'application » (ou « Ajouter à l'écran d'accueil »).
3. Une fois installée, l'application fonctionne sans réseau : tous ses fichiers sont gardés sur le téléphone (`sw.js`).
4. Après une mise à jour des fichiers, changer le nom du cache dans `sw.js` (`guitare-v2` → `guitare-v3`) pour que le téléphone la récupère.

## Fichiers
- `index.html` – l'application
- `manifest.webmanifest`, `icon-*.png` – installation sur l'écran d'accueil
- `sw.js` – fonctionnement hors connexion
- `fonts/sora-latin.woff2` – police Sora (licence SIL Open Font License 1.1)
