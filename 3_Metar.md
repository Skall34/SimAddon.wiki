# Manuel Utilisateur — Plugin Meteo

Ce manuel décrit l’utilisation du plugin **Meteo** pour SimAddon. Ce plugin permet de consulter et d’afficher les informations météorologiques (METAR, TAF, etc.) pour les aéroports et la position courante dans le simulateur.

---

## Sommaire

- [Présentation](#présentation)
- [Installation et accès](#installation-et-accès)
- [Fonctionnalités principales](#fonctionnalités-principales)
- [Utilisation du plugin](#utilisation-du-plugin)
- [FAQ et dépannage](#faq-et-dépannage)
- [Contact](#contact)

---

## Présentation

Le plugin **Meteo** fournit des informations météorologiques aéronautiques en temps réel pour les aéroports et la position de l’avion dans le simulateur. Il permet d’afficher les METAR, TAF, QNH, vent, température, visibilité, et d’autres paramètres essentiels pour la préparation et le suivi du vol.
Les informations seront issues du réseau séléctionné dans le menu contextuel (IVAO ou VATSIM).

---

## Installation et accès

1. **Installation** :  
   Le plugin est automatiquement installé par défaut avec SimAddon.
2. **Lancement** :  
   Démarrez SimAddon. Le plugin s’intègre automatiquement à l’interface principale.

---

## Fonctionnalités principales

![Aperçu du plugin Meteo](Metar.png)


- Affichage du METAR et TAF pour un aéroport sélectionné ou la position courante
- Recherche d’un aéroport par code ICAO
- Affichage des paramètres météo détaillés : QNH, vent, température, visibilité, etc.
- Rafraîchissement manuel ou automatique des données météo
- Intégration avec la position de l’avion dans le simulateur

---

## Utilisation du plugin

### 1. Sélection d’un aéroport

- Entrez le code ICAO de l’aéroport dans le champ prévu à cet effet.
- Cliquez sur le bouton de recherche ou validez avec la touche Entrée.
- Les informations METAR et TAF s’affichent automatiquement.

### 2. Météo à la position courante

- Cliquez sur le bouton « Météo à la position » (si disponible).
- Le plugin récupère et affiche la météo correspondant à la position actuelle de l’avion.

### 3. Rafraîchissement des données

- Cliquez sur le bouton « Rafraîchir » pour mettre à jour les informations météo.
- Le plugin peut également rafraîchir automatiquement les données à intervalle régulier (selon configuration).

### 4. Lecture des informations

- Les champs affichent :
  - **METAR** : observation météo actuelle
  - **TAF** : prévisions météo
  - **QNH** : pression au niveau de la mer
  - **Vent** : direction et force du vent
  - **Température** : température de l’air
  - **Visibilité** : distance de visibilité horizontale
  - **Autres** : humidité, point de rosée, etc.

---

## FAQ et dépannage

- **Aucune donnée météo affichée ?**  
  Vérifiez votre connexion Internet et le code ICAO saisi.
- **Le METAR ou TAF n’est pas à jour ?**  
  Cliquez sur « Rafraîchir » ou attendez le prochain rafraîchissement automatique.
- **Erreur de récupération météo ?**  
  Assurez-vous que l’aéroport existe et que le service météo est disponible.

---

## Contact

Pour toute question ou suggestion, consultez le dépôt GitHub du projet :  
[https://github.com/Skall34/SimAddon](https://github.com/Skall34/SimAddon)

---

Bon vol avec le plugin Meteo !