
## Introduction

Bienvenue dans la documentation utilisateur de **SimAddon** et de ses plugins. SimAddon est une suite modulaire destinée à enrichir votre expérience de simulation de vol sous Windows, en intégrant des outils avancés pour le suivi, la planification, la météo, la communication et la gestion de vos vols. Chaque plugin apporte des fonctionnalités spécifiques, accessibles depuis l’interface principale de SimAddon.

## Vue d’ensemble des plugins et de leurs fonctionnalités

- **Flight Recorder**  
  Enregistre automatiquement toutes les phases de vos vols (démarrage moteur, décollage, atterrissage, arrêt moteur, crash). Il collecte les performances, gère les missions, analyse le vol, sauvegarde l’historique localement et permet la soumission des rapports de vol.

- **Flightplan**  
  Permet d’importer, de créer et de suivre des plans de vol aux formats standards (Little Navmap, SimBrief, FMS, CSV). Il affiche la liste des waypoints, les distances, les routes magnétiques, et propose un suivi automatique de la progression du vol.

- **Meteo**  
  Affiche en temps réel les informations météorologiques (METAR, TAF, QNH, vent, température, visibilité, etc.) pour n’importe quel aéroport ou la position courante de l’avion. Intègre la recherche par code ICAO et le rafraîchissement automatique.

- **ATIS**  
  Permet de consulter et d’écouter les informations ATIS (Automatic Terminal Information Service) pour les aéroports, incluant météo, pistes actives, QNH, vent, température, et autres données essentielles à la préparation du vol.

- **VatsimRadar (ATC)**  
  Affiche sur une carte interactive le trafic en ligne et la couverture ATC du réseau VATSIM. Permet de visualiser les avions, les contrôleurs, d’obtenir des informations détaillées et de suivre le trafic en temps réel.

- **Chartfox**  
  Donne un accès direct aux cartes aéronautiques Chartfox (approche, départ, sol, etc.) pour la plupart des aéroports du monde, facilitant la préparation et la gestion des vols IFR/VFR.

- **Comm**  
  Centralise la gestion des fréquences radio (COM1, COM2, ATIS, ATC, etc.), permet de consulter, sélectionner et activer rapidement les fréquences disponibles selon la position ou le plan de vol.

---

Grâce à cette architecture modulaire, SimAddon s’adapte à tous les profils de pilotes virtuels, du débutant à l’expert, et vous accompagne dans toutes les étapes de vos vols, de la préparation à l’analyse post-vol.

## Compatibilité avec les simulateurs de vol

SimAddon utilise les plugins FSUIPC (pour MSFS2020, MSFS2024 et Prepar3D) et XUIPC (pour X-Plane).

## Installation

1) Installation automatique:

- Décompactez l'archive simaddon_setup_X.Y.Z.zip
- Lancez le programme d'installation simaddon_setup_X.Y.Z.exe
- L'installation de simaddon commence, suivez les instructions.

2) Installation manuelle:

- Copiez l'archive SimAddon_zip_X.Y.Z.zip dans le dossier destiné à héberger l'application.
- Décompactez l'archive.
- L'executable à lancer est "SimAddon.exe".

## Lancement

1) Lancement manuel
SimAddon peut simplement être lancé manuellement avant ou après le démarrage du simulateur de vol, en double-cliquant sur son icone.

2) Lancement automatique.
- Pour MSFS : Trouvez le dossier de Microsoft FLight Simulateur, il doit contenir un fichier "exe.xml".
    - Faites une copie de sauvegarde de ce fichier avant de l'éditer.
    - Ouvrez le fichier exe.xml dans un éditeur de texte de type notepad.
    - Ajoutez la section suivante : 
    ```xml
	<Launch.Addon>
		<Disabled>False</Disabled>
		<ManualLoad>False</ManualLoad>
		<Name>Flight Recorder</Name>
		<Path>C:\Chemin\vers\SimAddon.exe</Path>
		<CommandLine>-auto</CommandLine>
		<NewConsole>False</NewConsole>
	</Launch.Addon>
    ```
    N'oubliez pas d'adapter le chemin (`Path`) à l'emplacement réel de votre installation SimAddon.
    - Note : Le paramètre "-auto" permet l'arret automatique de l'application quand le simulateur est arreté.
    
- Pour XPlane
    - Pour démarrer automatiquement SimAddon pour XPlane, il est conseillé de créer un script batch qui démarre SimAddon, puis XPlane.

## Menu contextuel

![Menu contextuel](Menu.png)

Le Menu contextuel est accessible depuis la zone des onglets en haut de la fenêtre. Il donne accès à une série d'options/fonctionnalités :
- Documentation : Ouvre la page wiki du projet (cette page).
- Always On Top : SimAddon sera toujours visible, au dessus des autres fenêtres.
- Auto hide : Dès la détection du démarrage des moteurs, la fenêtre SimAddon sera réduite. Inversement, lors de l'arrêt des moteurs, la fenêtre SimAddon sera restaurée.
- Screenshot : Prend un copie d'écran de l'écran principal, et met l'image dans le presse papie de windows. 
- Open web site: Ouvre le site web de la compagnie. (par défaut : https://www.skywings.ovh)
- Open trace folder: Ouvre le dossier contenant plusieurs fichiers utilisés par SimAddon, dont le fichier des traces. Ce fichier est re-créé à chaque démarrage de simmadon, et permet aux developpeurs d'analyser le comportement de l'application. N'hésitez pas à nous envoyer ce fichier si vous remarquez un comportement anormal de l'application.
- Network: Permet de choisir le réseau sur lequel vous volez. Deux choix : IVAO ou VATSIM.
- Affichage/masquage des plugins. Pour chaque plugin, vous pouvez décider si vous désirez afficher ou masquer le plugin. Par exemple, si vous n'utilisez pas les plugin ATIS et Comm, vous pouvez les masquer.

## Nouveautés récentes (ACARS 6.1.x)

- **Vol de contrôle post-maintenance** : un avion sortant de maintenance est marqué « CPM à faire » et ne peut voler qu’avec la mission de contrôle. Dans la fenêtre de sauvegarde du vol, les cases « limite de décrochage effectuée (stall) » (obligatoire) et « arrêt moteur effectué » (obligatoire si bimoteur) sont proposées — elles sont grisées (et décochées) si la mission choisie n’est pas une mission de contrôle. Une fois le vol validé, l’avion est remis en service automatiquement et une prime est versée au pilote. Voir [Flight Recorder](1_FlightRecorder#vol-de-contrôle-post-maintenance).
- **Filtrage mission ↔ avion** : quand vous changez de mission, la liste des immatriculations est rechargée et ne propose que les avions habilités ; à l’inverse, seules les missions compatibles avec l’avion choisi sont proposées. Les sélections sont conservées lors des changements (mission ↔ immatriculation).

## Plugins

- [Flight Recorder](1_FlightRecorder)
- [Flight Plan](2_FlightPlan)
- [Metar](3_Metar)
- [ATIS](4_ATIS)
- [Chartfox](5_Chartfox)
- [ATC](6_ATC)
- [Comm](7_Comm)

## FAQ & Troubleshooting.

En cas de problème avec l'application, n'hésitez pas à récupérer et à nous envoyer le fichier de traces "SimAddon.log" situé dans le dossier de simaddon, accessible via le menu "Open trace folder". Si vous avez déja redémarré SimAddon, le précédent fichier de log est encore accessible sous le nom "SimAddon.bak".
![Dossier de travail de simaddon](simaddonFolder.png)
