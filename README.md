# Drone vers CRIMSON

Place des photos de drone sur la carte et produit les fichiers à glisser dans la SITAC de CRIMSON Tactic.

**Ouvrir l'outil : https://sdisgilbert.github.io/drone-crimson/**

- **Points photo** : position du drone, axe de vue et zone vue, en KML ou KMZ.
- **Fond de carte** : photo prise caméra à -90°, enregistrée en GeoTIFF Lambert 93 (EPSG:2154).
- **Réunion de plusieurs vues** : photos à -90° et orthophotos GeoTIFF Lambert 93 assemblées dans un seul GeoTIFF.
- **Calage** : hauteur, cap et position se corrigent sur la photo aérienne IGN.

Utiliser les JPG d'origine du drone DJI : la position et l'orientation sont lues dans le fichier.

Les photos restent sur l'ordinateur. Seul le fond de carte IGN est chargé depuis internet.

L'import dans CRIMSON reste à valider sur la base formation avant tout usage opérationnel.

Bibliothèques embarquées : Leaflet 1.9.4 (BSD-2), geotiff.js 2.1.3 (MIT, © EOX IT Services GmbH). Polices : Bebas Neue et Barlow Semi Condensed (OFL). Logo : Sapeurs-pompiers de la Gironde, tous droits réservés.
