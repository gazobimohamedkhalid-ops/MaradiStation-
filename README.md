# Maradi Station

Application web progressive (PWA) en français, conçue pour la ville de Maradi.

## Fonctions présentes
- Carte centrée sur Maradi (fond OpenStreetMap).
- Bouton de géolocalisation GPS.
- Interface de recherche prête à être reliée à un répertoire de stations.
- Installation possible comme application web depuis un navigateur compatible.

## À compléter avant une utilisation réelle
Les coordonnées des stations-service de Maradi ne sont pas incluses, car elles doivent être vérifiées. Il faut les ajouter dans `app.js` après collecte de positions fiables. La recherche de stations et le calcul de proximité/itinéraire seront alors reliés à ces données.

## Lancer
Ouvrir `index.html` via un hébergement HTTPS (par exemple GitHub Pages). La carte et la géolocalisation nécessitent une connexion internet et l'autorisation GPS.

## APK Android
Ce dossier est une PWA, pas encore un APK natif. Pour produire un APK installable, il faudra ensuite l'empaqueter avec un outil Android (par exemple Capacitor) et générer/sign­er le paquet Android.
