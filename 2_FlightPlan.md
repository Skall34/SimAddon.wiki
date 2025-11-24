# Manuel Utilisateur — Plugin Flightplan

Ce manuel décrit l’utilisation du plugin **Flightplan** pour SimAddon. Il permet d’importer, de créer, de suivre et de sauvegarder des plans de vol au format Little Navmap, SimBrief, FMS ou CSV.

---

## Sommaire

- [Présentation](#présentation)
- [Installation et accès](#installation-et-accès)
- [Fonctionnalités principales](#fonctionnalités-principales)
- [Import d’un plan de vol](#import-dun-plan-de-vol)
- [Création d’un bushtrip](#création-dun-bushtrip)
- [Suivi du vol et des waypoints](#suivi-du-vol-et-des-waypoints)
- [Sauvegarde du plan de vol](#sauvegarde-du-plan-de-vol)
- [FAQ et dépannage](#faq-et-dépannage)
- [Contact](#contact)

---

## Présentation

Le plugin **Flightplan** permet de charger, visualiser et suivre un plan de vol dans SimAddon. Il prend en charge plusieurs formats de fichiers et propose une interface pour la création de bushtrips personnalisés.

---

## Installation et accès

1. **Installation** :  
   Le plugin est automatiquement installé par défaut avec SimAddon.
2. **Lancement** :  
   Démarrez SimAddon. Le plugin s’intègre automatiquement à l’interface principale.

---

## Fonctionnalités principales

![Aperçu du plugin Flightplan](FlightPlan.png)


- Import de plans de vol aux formats `.fplan`, `.lnmpln`, `.xml` (SimBrief), `.fms`
- Import direct de plan de vol Simbrief
- Récupération de briefing de vol Simbrief
- Création de bushtrips personnalisés à partir d’une liste d’aéroports
- Affichage de la liste des waypoints, distances et routes magnétiques
- Suivi automatique de la progression du vol et des waypoints atteints
- Sauvegarde du plan de vol (format `.fplan` ou `.csv`)
- Affichage des commentaires associés à chaque étape

---

## Configuration

1. Cliquez sur le bouton **...**.
2. Dans le menu, choisir **Settings**
![Settings](FlightPlan_settings.png)
3. Entrer votre nom d'utilisateur Simbrief. Ce nom peut être retrouvé dans simbrief
![Capture Simbrief ](FlightPlan_simbrief_username.png)
4. Selectionner le dossier dans lequel seront stockés les briefings de plans de vol.


## Import d’un plan de vol

1. Cliquez sur le bouton **...**.
2. Dans le menu, choisir **Import**
3. Sélectionnez le fichier à importer parmi les formats supportés :
   - `.fplan` (SimAddon/Little Navmap)
   - `.lnmpln` (Little Navmap)
   - `.xml` (SimBrief)
   - `.fms` (X-Plane, etc.)
4. Le plan de vol est chargé et affiché dans la liste des waypoints.
5. La distance totale du vol est calculée et affichée.

![Exemple d'un plan de vol importé de simbrief](Bushtrip_suivi.png)

Exemple d'import d'un plan de vol généré par simbrief, pour un vol entre Montpellier (LFMT) et Domerat (LFLT)

## Import direct du dernier plan de vol depuis Simbrief

1. Faire un click-droit sur le plugin de flightplan.
2. Dans le menu, choisir **SimBrief**, puis **Get last flightplan**
3. Si vous n'avez pas saisi votre nom d'utilisateur dans les settings, il vous sera demandé de la faire. Voir la partie configuration.
4. Le plan de vol est téléchargé directement depuis SimBrief.

## Ouverture du briefing de vol SimBrief

1. Cliquez sur le bouton **...**
2. Dans le menu, choisir **SimBrief**, puis **Get flight briefing**
3. Le briefing est téléchargé si besoin, et ouvert dans votre aplpication pdf par défaut.


---

## Création d’un bushtrip

Le bushtrip creator permet deux choses : 
- A partir d'un aéroport de départ, vous choisissez une vitesse moyenne pour votre avion, et un temps maximum de vol. Le plugin listera tous les aéroports atteignables.
- En choisissant l'option "multi-hop", pour pourrez indiquer un départ, une arrivée, et le temps maximum de chaque vol. Le plugin trouvera un plan de vol global avec toutes les étapes à faire. Par exemple, pour aller de Montpellier (LFMT), à Gatwick (EGKK), par des vols d'une heure maximum, avec un avion ayant une vitesse moyenne de 180 noeuds, le système conseille 3 étapes : 
- LFMT(Montpellier) -> LFLT(Montlueon-Domerat)
- LFLT(Montlueon-Domerat) -> LFOE (Evreux)
- LFOE (Evreux) -> EGKK (Gatwick)

![Aperçu du createur de bushtrip](BushtripCreator.png)
1. Depuis le manu **...** Cliquez sur **Create**.
2. Sélectionnez les paramètres : aéroports de départ et d’arrivée, vitesse, temps maximum de vol.
3. Validez la création : le plan de vol est généré et prêt à être suivi.
4. Cliquez sur OK pour accepter le plan de vol choisi.
5. Dans l'interface principale du plugin, le plan de vol peut être sauvegardé avec depuis le menu "export"

![Aperçu du plan de vol global](Bushtrip_plan.png)

---

## Suivi du vol et des waypoints

- La progression est suivie automatiquement : le plugin détecte l’approche et le passage de chaque waypoint.
- Le waypoint courant est surligné en vert, les waypoints déjà franchis en bleu.
- Les distances et routes magnétiques vers le prochain waypoint sont affichées.
- Les commentaires associés à chaque étape sont visibles dans la zone dédiée.
- Double-cliquez sur un waypoint pour le sélectionner manuellement si besoin.

---

## Sauvegarde du plan de vol

- Cliquez sur **Sauvegarder le plan de vol** pour enregistrer le plan courant au format `.fplan` (JSON) ou `.csv`.
- Le fichier sauvegardé contient la progression (waypoint courant) pour une reprise ultérieure.

---

## Astuce

Lorsque vous créez, ou importez un plan de vol, la destination est automatiquement transmise aux autres plugins. Par exemple, le METAR affichera directement la météo au départ.

## FAQ et dépannage

- **Le plan de vol ne s’affiche pas ?**  
  Vérifiez le format du fichier et sa validité.
- **Impossible de créer un bushtrip ?**  
  Assurez-vous d’avoir sélectionné au moins deux aéroports.
  Parfois, les données indiquées ne permettent pas de trouver une route.
- **Les distances ou routes semblent incorrectes ?**  
  Vérifiez la base de données des aéroports et la déclinaison magnétique.

---

## Contact

Pour toute question ou suggestion, consultez le dépôt GitHub du projet :  
[https://github.com/Skall34/SimAddon](https://github.com/Skall34/SimAddon)

---

Bon vol avec le plugin Flightplan !