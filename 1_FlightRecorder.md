# Manuel Utilisateur — SimAddon Flight Recorder

Bienvenue dans le manuel utilisateur du module **Flight Recorder** de SimAddon. Ce guide vous accompagne dans l’utilisation des principales fonctionnalités du plugin d’enregistrement de vol, de la préparation à la sauvegarde de vos vols.

---

## Sommaire

- [Présentation](#présentation)
- [Installation et lancement](#installation-et-lancement)
- [Interface principale](#interface-principale)
- [Démarrer un vol](#démarrer-un-vol)
- [Enregistrer et soumettre un vol](#enregistrer-et-soumettre-un-vol)
- [Gestion des avions et missions](#gestion-des-avions-et-missions)
- [Vol de contrôle post-maintenance](#vol-de-contrôle-post-maintenance)
- [Gestion des incidents et états spéciaux](#gestion-des-incidents-et-états-spéciaux)
- [FAQ et dépannage](#faq-et-dépannage)
- [Contact et support](#contact-et-support)

---

## Présentation

Le module **Flight Recorder** permet de suivre, enregistrer et analyser vos vols dans le simulateur. Il gère automatiquement les étapes du vol (démarrage moteur, décollage, atterrissage, arrêt moteur, crash) et collecte les performances pour chaque segment.

---

## Installation et lancement

1. **Installation** :  
   Le plugin est automatiquement installé par défaut avec SimAddon.
2. **Lancement** :  
   Démarrez SimAddon. Le plugin s’intègre automatiquement à l’interface principale.

---

## Interface principale

![Interface principale du Flight Recorder](FlightRecorder.png)

- **Sélection de l’avion** :  
  Utilisez la liste déroulante pour choisir l’immatriculation de l’avion.
- **Mission** :  
  Sélectionnez la mission à effectuer.
- **Callsign** :  
  Saisissez votre indicatif (format : `SKY1234`). Cliquez sur `Appliquer` pour sauvegarder.
- **Informations de vol** :  
  Les champs de carburant, aéroports, horaires et performances sont mis à jour automatiquement.
- **Boutons principaux** :
  - `Sauvegarder le vol` : Enregistre et soumet le vol.
  - `Réinitialiser le vol` : Remet à zéro les données pour un nouveau vol.
  - `Flightbook` : Affiche l’historique local des vols.

---

## Premier lancement

/!\ Au premier lancement, entrez votre callsign, et cliquez sur le bouton "Apply" 

## Vérifications

Les 5 LEDS à droite de l'interface permette de valider quelques vérifications. Si la LED est verte, la vérification est OK. Si la LED est rouge, la vérification détecte une erreur. Une LED grise signifie que la vérification n'est pas possible.
Dans l'ordre ces 5 LEDS vérifient ;
- Validité du callsign
- Validité de l'immatriculation de l'avion
- Validité du fret disponible à l'aéroport de départ
- Validité de l'avion par rapport à l'immatriculation
- Validité de la charge utile de l'avion

Note: La validité du couple avion/immatriculation doit être rensignée une première fois par chaque utilisateur.
- Si la LED est rouge, et que vous êtes sur que l'avion correspond bien à cette immatriculation, double-cliquez sur une des deux LEDS rougs. Le système enregistrera cette association immatricumation/avion, et les LEDS passeront en vert.
- Si vous avez par erreur fait une mauvaise association, double-cliquez sur une des deux LEDS vertes, et cette association sera supprimée du système. Les LEDS doivent repasser en rouge.


## Démarrer un vol

1. **Préparation** :
   - Vérifiez que le callsign est correct.
   - Sélectionnez l'immatriculation de l’avion et la mission.
2. **Démarrage moteur** :
   - Le plugin détecte automatiquement le démarrage moteur et passe en mode enregistrement.
   - Les informations de départ (carburant, position, heure) sont capturées.
3. **Décollage** :
   - Le décollage est détecté automatiquement.
   - Les performances de décollage sont enregistrées.

---

## Enregistrer et soumettre un vol

1. **Atterrissage** :
   - L’atterrissage est détecté automatiquement.
   - Les performances d’atterrissage sont enregistrées.
2. **Arrêt moteur** :
   - L’arrêt moteur marque la fin du vol.
   - Les informations d’arrivée sont capturées.
3. **Sauvegarde** :
   - Cliquez sur `Sauvegarder le vol`.
   - Vérifiez et complétez les informations dans la fenêtre de sauvegarde.
   - Validez pour enregistrer localement et/ou envoyer les données au serveur.

---

## Gestion des avions et missions

- **Base locale d’avions** :
  - Double-cliquez sur l’icône avion pour associer/dissocier une immatriculation à un type d’avion.
- **Missions** :
  - Les missions disponibles sont chargées automatiquement depuis la base de données.
  - **Filtrage mission ↔ avion** : quand vous changez de mission, la liste des immatriculations est rechargée et ne propose que les avions habilités pour cette mission ; à l’inverse, quand vous choisissez un avion, seules les missions compatibles avec son type d’appareil sont proposées. La sélection de l’immatriculation est conservée lors d’un changement de mission, et celle de la mission lors d’un changement d’avion. Un vol avec une mission incompatible est rejeté par le serveur.

---

## Vol de contrôle post-maintenance

Un appareil qui sort de maintenance porte le badge « CPM à faire » (pastille orange sur la page Flotte du site web) : il ne peut voler qu’avec la mission de contrôle.

Dans la fenêtre de sauvegarde du vol (`Sauvegarder le vol`) :
- cochez « limite de décrochage effectuée (stall) » : **obligatoire** pour valider le vol de contrôle ;
- cochez « arrêt moteur effectué » : obligatoire uniquement si l’appareil est **bimoteur** ;
- ces deux cases sont grisées (et décochées) dès que la mission choisie n’est pas une mission de contrôle.

Une fois le vol de contrôle accepté par le serveur, l’appareil est remis en service automatiquement et une prime est versée au pilote (réglable par l’administrateur dans les variables du site).

---

## Gestion des incidents et états spéciaux

- **Pause du simulateur** :
  - Le temps de pause est détecté et affiché (arrondi à la seconde).
- **Crash ou sortie de piste** :
  - Les incidents sont détectés et enregistrés dans les performances du vol.
- **Ravitaillement** :
  - Un ravitaillement au sol est détecté automatiquement.

---

## FAQ et dépannage

- **Le bouton de sauvegarde est grisé** :
  - Vérifiez que le vol est terminé (atterrissage et arrêt moteur détectés).
- **Erreur sur l’immatriculation** :
  - Vérifiez l’association entre l’avion du simulateur et l’immatriculation sélectionnée.
- **Aéroport non détecté** :
  - Assurez-vous que la base de données des aéroports est à jour.
- **J'ai oublié de démarrer SimAddon, puis-je le démarrer maintenant sans perdre mon vol ?**:
  - Oui, en particulier si vous êtes encore au sol. Même si les moteurs sont déjà démarrés, le FlightRecorder détectera l'avion, la position, et le fait qu'un vol est en cours.
  - Note: Si vous êtes déja en vol, FlightRecorder associera le début du vol à l'aéroport le plus proche.
  - Dans tous les cas, les informations enregistrées pourront être modifiées manuellement dans la fênetre de sauvegarde/envoi du vol.


---

## Contact et support

Pour toute question ou problème, consultez la documentation en ligne ou contactez le support via le dépôt GitHub du projet :  
[https://github.com/Skall34/SimAddon](https://github.com/Skall34/SimAddon)

---

Bon vol avec SimAddon Flight Recorder !
