# Définition de la cible du projet pour la session

## Participants

1. Jennifer Marcotte

1. William Crépault

1. Élie Caron

1. David Gagnon

1. Charles-André L'Écuyer

## Personas

### Professeur 
Enseignant de sciences au secondaire qui cherche à éveiller la curiosité pour les STIM chez ses élèves.

### Étudiant 
Élève du secondaire qui s'intéresse au STIM ou à l'art.

### Opérateur 
Personne qui construit, manipule et lance une fusée. 

### Concepteur
Employé travaillant à la conception du projet avant sa mise en marché.

# Énumération des besoins exprimés par le client

### Liste de vérification de l'état du projet en date du 13 mai 2025
Ce qui est fait :
- Importation du projet de base en C++.
- Révision du code de base en C++.
- Création d'une page Web pour visualiser un fichier .CSV de données télémétriques sous 
  forme de graphique.
- Création d'un template Excel pour importer automatiquement les données du fichier 
  .CSV sous forme de graphiques.
- Première ébauche du guide d'utilisation de la fusée débutante.
- Première ébauche du guide de construction de la fusée débutante.
- Création du guide de sécurité de la fusée.
- Création de schémas de montage de la fusée.
- Création des PCB.
- Achat des composants électroniques.
- Rédaction d'instructions de fabrication et d'instructions d'assemblage des composants 
  électroniques pour fusée intermédiaire.
- Création d'un deuxième environnement physique.
- Création d'une animation sur panneau LEDs.
- Création d'une interface web pour créer des animations pour le panneau LEDs.
- Utiliser cette interface web pour gérer les animations sur le ESP32. 
- Assemblage des composants électroniques.
- Configuration des capteurs et données à enregistrer - front et back end.
- Création d'un bouton de lancement pour débuter l'animation du décompte et l'acquisition de données.
- Création d'un site web pour brûler le firmware sur le ESP32.
- Héberger le site web sur Github.
- Création d'un Github public pour le projet complet.
- Pipeline pour pousser le projet sur le Github public.
- Pipeline pour pousser le firmware sur Github lorsque le main sur Azure est changé.
- Construction du moteur à eau.
- Pose de panneaux LED.
- Implémentation de fonctionnalités dans le code pour le visuel esthétique et pratique 
  de la fusée.

En cours :

- Optimiser la gestion des animations pour qu'elles contiennent plus de frames
- Création de fusée v2 en bouteille de plastique PET de 2L  
- Implantation des composantes de la fusée v1 à la fusée v2
- Création du Lexique

À faire :

- Prise de photos et ajout d'images pour la documentation.
- Création du lexique


### Priorité des besoins à combler pour la session
1. Tester le lancement de la fusée.
    
2. Création d'un site web pour le flash du firmware.
      
3. Permettre la configuration des capteurs et des données de télémétries.

4. Configuration du github public.

5. Création et configuration d'animations (panneaux LEDs).

6. Configuration et installation des panneaux LEDS

7. Retravailler la documentation, ajouter des photos ou vidéos.
    
## Technologies utilisées

### DevOps
- En production

Branche de code stable, utilisé officiellement dans la fusée 

Aller chercher la version stable du logiciel dans la branche main et l'implanter dans le ESP32 qui sera utilisé pour la fusée. Transférer ensuite le ESP32 dans le coeur de la fusée et effectuer les connexions nécessaires.

- En développement

Branche utilisée pour le développement. C'est l'endroit où l'on pousse nos nouvelles fonctionnalités à tester.

Pour la création de nouvelles fonctionnalités, créer une nouvelle branche spécifique à la fonction. Faire un pull request de la nouvelle fonction créée. Un pipeline de test de compilation sera activé automatiquement. Lorsque le pipeline passe, une approbation sera demandé pour pousser la fonctionnalité sur la branche Dev.  

### Langages / Logiciels / Librairies
- Azure DevOps
- Visual studio code version 1.98.0
- HTML 5
- JavaScript
- Tailwind CSS
- Microsoft Excel 
- C++ 17
- Platformio version 3.3.4
  - Librairies :
    - adafruit/Adafruit BME280 Library@^2.1.3
    - adafruit/Adafruit ADXL345@^1.3.4
    - adafruit/RTClib@^1.12.5
    - madhephaestus/ESP32Servo@^3.0.6 
    - https://github.com/tzapu/WiFiManager
    - bblanchon/ArduinoJson@^7.2.1
    - fastled/FastLED@^3.9.14
    - marcmerlin/FastLED NeoMatrix@^1.2
    - adafruit/Adafruit SSD1306@^2.5.13

### Matériaux utilisés
- Tuyau de PVC de 4" (intérieur) Schedule 40
- Tuyau de PVC de 3"
- Tuyau de PVC de 2"
- Tuyau de PVC de 1" 1/2
- Tuyau de PVC de 3/4"
- Capuchon mâle de 4" avec bouchon et joint torique étanche
- Joint femelle de 4"
- Réduit court mâle de 4" à 3"
- Réduit court mâle de 3" à 2"
- Réduit court mâle de 2" à 1"1/2
- Réduit de 2" à 1"1/2 formant une tuyère "Bell" simple
- Vis à pentures
- Vis et boulons #6-32
- Rivets et rondelles 1/8" en aluminium
- Œillets 3/8" en laiton
- Colle PVC pour l'assemblage
- Colle cyanoacrylate
- PLA imprimante 3D
- ABS imprimante 3D
- Parachute (nylon)
- Canne de peinture

### Pièces Électroniques
- MCU (ESP32)
- BME280 (Capteur température, pression, humidité, altitude)
- ADXL345 (Accéléromètre 3 axes)
- MG90S (Micro-servomoteur)
- D1 mini microSD Shield
- Batterie rechargable 9V
- Fils Mâle-Mâle
- Fils Mâle-Femelle
- Carte microSD 32gig
- Pile lithium 3V
- Écrans Oled
- WS2812 panneaux LEDS
- PCBs customs (switch, esp32)