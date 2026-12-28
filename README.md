# FunOClock : mises à jour

Ce dépôt contient les versions publiées du firmware de **FunOClock**, une horloge qui donne l'heure en toutes lettres.

*This repository hosts the firmware releases of FunOClock, a clock that tells the time in words.*

## Vous avez une horloge

Il n'y a rien à télécharger ici : l'horloge lit elle-même ces fichiers, à l'adresse `https://update.fun-o-clock.ch/`. À partir de la version 1.3.0, elle cherche une nouvelle version une fois par jour et la propose dans sa page web, onglet **Système**. Rien ne s'installe sans votre accord.

## Contenu

| Fichier | Rôle |
|---|---|
| `stable.manifest` | Dernière version : numéro, date, taille, empreinte et nouveautés, avec leur signature |
| `<version>/app.bin` | Firmware, pages web comprises |
| `<version>/LICENCES.txt` | Licences et auteurs des bibliothèques utilisées |
| `<version>/relier.tar.gz` | De quoi refaire le firmware avec une autre version des bibliothèques sous LGPL, avec le mode d'emploi |
| `sources/` | Code source de ces bibliothèques : cœur Arduino pour ESP32 et Adafruit NeoPixel |

Un dossier de version ne change plus après sa publication. Seul `stable.manifest` est remplacé.

## Sécurité

- `stable.manifest` est signé (ECDSA P-256, SHA-256). L'horloge le refuse si la signature n'est pas la nôtre.
- Il contient l'empreinte SHA-256 du firmware. L'horloge la vérifie avant d'activer la nouvelle version.
- Si la nouvelle version ne démarre pas correctement, l'horloge revient à la précédente.

## Matériel

Ces fichiers sont prévus pour l'horloge FunOClock (ESP32-C3, matrice de 16 × 16 LED) et ne conviennent pas à un autre appareil.

## Code source

Le code du firmware n'est pas publié pour l'instant. Les bibliothèques libres qu'il utilise restent soumises à leurs propres licences, indiquées avec chaque version.
