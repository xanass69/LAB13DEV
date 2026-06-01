# LAB13DEV

# Lab13mob - Application de Géolocalisation

## Description
Application Android permettant de suivre la position GPS de l'appareil en temps réel, de l'enregistrer sur un serveur distant via une API PHP, et d'afficher les positions enregistrées sur une carte interactive utilisant OpenStreetMap.

## Fonctionnalités

- **Suivi GPS en temps réel** : Récupère la latitude, longitude, altitude et précision du signal.
- **Synchronisation serveur** : Envoie les coordonnées au serveur via des requêtes HTTP POST (Volley).
- **Carte interactive** : Affiche les marqueurs de position sur une carte utilisant la bibliothèque OSMDroid.
- **Gestion des permissions** : Demande dynamiquement l'accès à la localisation et à l'état du téléphone.

## Configuration requise

### 1. Backend (PHP/MySQL)

L'application communique avec un serveur local (ex: WAMP, XAMPP).

- **Dossier** : `map_project/`
- **Fichiers attendus** :
  - `createPosition.php` : Pour insérer une nouvelle position.
  - `getPosition.php` : Pour récupérer la liste des positions.
- **Base de données** : MySQL

### 2. Configuration Android

- **Adresse du serveur** : Par défaut réglée sur `10.0.2.2` (localhost pour l'émulateur Android).
- **Sécurité réseau** : Un fichier `network_security_config.xml` est inclus pour autoriser le trafic en clair (HTTP) vers le serveur local.

## Bibliothèques utilisées

| Bibliothèque | Utilisation |
|--------------|--------------|
| OSMDroid     | Affichage des cartes OpenStreetMap |
| Volley       | Communications réseau |

## Installation

1. Cloner le projet.
2. Ouvrir le dossier avec Android Studio.
3. S'assurer que le serveur local est configuré avec les fichiers PHP requis.
4. Lancer l'application sur un émulateur ou un appareil physique.


<img width="469" height="269" alt="13dvv" src="https://github.com/user-attachments/assets/e69cacc1-6217-4b09-af7e-551aa1b3218a" />

## Licence

[Type de licence, ex: MIT]
