# Manuel Utilisateur — Plugin ATC (VatsimRadar)

Ce manuel décrit l’utilisation du plugin **VatsimRadar** pour SimAddon. Ce plugin permet de visualiser en temps réel le trafic aérien et la couverture ATC du réseau VATSIM directement dans votre simulateur.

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

Le plugin **VatsimRadar** intègre une carte radar interactive affichant le trafic en ligne et les contrôleurs aériens (ATC) connectés sur le réseau VATSIM. Il utilise une interface moderne basée sur WebView2 pour une expérience fluide et visuelle.

---

## Installation et accès

1. **Installation** :  
   Le plugin est automatiquement installé par défaut avec SimAddon.
2. **Lancement** :  
   Démarrez SimAddon. Le plugin s’intègre automatiquement à l’interface principale.

---

## Fonctionnalités principales

![Aperçu du radar ATC dans SimAddon](ATC.png)


- Affichage en temps réel du trafic VATSIM sur une carte interactive
- Visualisation des contrôleurs ATC connectés (positions, fréquences, secteurs)
- Informations détaillées sur les vols (indicatif, altitude, vitesse, plan de vol)
- Recherche et suivi d’un vol ou d’un contrôleur spécifique
- Rafraîchissement automatique des données

---

## Utilisation du plugin

### 1. Ouverture du radar

- Accédez à l’onglet « Radar » ou « ATC » dans SimAddon.
- La carte radar s’affiche automatiquement avec le trafic et les ATC en ligne.

### 2. Navigation sur la carte

- Utilisez la souris pour zoomer, dézoomer et déplacer la carte.
- Cliquez sur un avion ou un contrôleur pour afficher ses informations détaillées.

### 3. Recherche et suivi

- Utilisez la barre de recherche (si disponible) pour trouver un vol ou un ATC par indicatif.
- Cliquez sur un résultat pour centrer la carte sur la cible sélectionnée.

### 4. Rafraîchissement des données

- Les données sont mises à jour automatiquement à intervalle régulier.
- Vous pouvez forcer un rafraîchissement via le bouton dédié si nécessaire.

---

## FAQ et dépannage

- **La carte ne s’affiche pas ?**  
  Vérifiez que WebView2 est bien installé sur votre système.
- **Aucun trafic ou ATC n’apparaît ?**  
  Vérifiez votre connexion Internet et que le réseau VATSIM est opérationnel.
- **Erreur de chargement ou message d’erreur WebView2 ?**  
  Assurez-vous que `WebView2Loader.dll` est présent dans le dossier du plugin.

---

## Contact

Pour toute question ou suggestion, consultez le dépôt GitHub du projet :  
[https://github.com/Skall34/SimAddon](https://github.com/Skall34/SimAddon)

---

Bon vol connecté avec le plugin VatsimRadar !