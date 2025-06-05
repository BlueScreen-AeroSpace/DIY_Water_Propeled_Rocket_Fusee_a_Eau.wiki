 
**[Voir les liens vers les autres documentations](#Liens-vers-les-autres-documentations)**
### Structure du projet

Aperçu de la structure globale du code :
![StructureGlobaleProjet](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/StructureGlobaleProjet.png&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)


### Répartition des dossiers et fichiers principaux
- ###Le dossier data 
![DossierData](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/DossierData.png&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)
  Contient la partie web, qui permet de configurer la fusée, choisir des animations et appuyer sur le bouton lancement. Contient également les animations.
- ###Le dossier Actions
![DossierAction](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/Actions.png&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  C'est ici que l'on met les classes qui permettront de faire des "actions" par exemple mécaniques sur la fusée. 
- ### Le dossier Animation
![DossierAnimation](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/Animations.png&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

Contient tout ce qui concerne les animations

- ### Le dossier Managers
![DossierManagers](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/Managers.png&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  Contient les classes qui
possèdes différentes classes afin d'accomplir une tâche spécifique

- ### Le dossier Modules
![DossierModule](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/Modules.png&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  Contient tous les classes pour les capteurs de la fusée

## Détails des classes par dossier
### Dossier Action
### Classe `ActionEjectChute`

- **Rôle** :  
  Appelle le servo moteur pour faire une rotation, ce qui ouvrira les parachutes.
 
- **Relations** : dépend de `Action`

---

### Classe `Animation`

- **Rôle** :  
  Représente une animation.
---

### Classe `Color`

- **Rôle** :  
  Représente une couleur
---
### Classe `Frame`

- **Rôle** :  
  Représente une frame
---
### Classe `Pixel`

- **Rôle** :  
  Représente une pixel
---
### Dossier Managers
### Classe `ChuteManager`

- **Rôle** :  
  Gère la logique concernant le déploiement des parachutes (ex: calcul qui détermine quand déployer les parachutes)
---
### Classe `ConfigManager`

- **Rôle** :
Possède les configurations choisies par l'utilisateur
---

### Classe `CSV_TelemetryLogger`

- **Rôle** :
Créer le fichier CSV et prépare l'entête du fichier qui contiendra les données récoltées
---
### Classe `DataLoggerManager`

- **Rôle** :
Gère la logique d'enregistrement des données
---
### Classe `DELPanelManager`

- **Rôle** :

---

### Classe `LaunchManager`
- **Rôle** :
Gère la logique pour partir le décompte pour le lancement
---

### Classe `SpeedManager`
- **Rôle** :
Calcul la vitesse de vol de la fusée en mètre/seconde
---
### Classe `WebManager`
- **Rôle** :
Reçoit les configurations/les requêtes du site Web et les affecte aux classes appropriées 
---
### Classe `WebSerialManager`
- **Rôle** :
Sert à recevoir des commandes
---
### Classe `WebManager`
- **Rôle** :
Reçoit les configurations/les requêtes du site Web et les affecte aux classes appropriées 
---
### Dossier Modules
### Classe `ADXL345Sensor`
- **Rôle** :
   Récolte les valeurs des axes des x ,y et z. Donne une valeur d'accélération en g
---
### Classe `BME280Sensor`
- **Rôle** :
   Récolte les données d'altitude, température, humidité et pression
---
### Classe `BME280Sensor`
- **Rôle** :
   Récolte les données d'altitude, température, humidité et pression
---
### Classe `DS1307Clock`
- **Rôle** :
   Récolte la date et l'heure à toute les 100 millisecondes
---
### Classe `SD_Shield`
- **Rôle** :
   représente l'objet qui possède la carte micro sd. La carte micro sd contient le fichier de données
---
### Classe `Sensor`
- **Rôle** :
   Objet qui représente un capteur.
---
### Classe `ServoMotor`
- **Rôle** :
   Effectue une rotation pour ouvrir le conteneur des parachutes. 
---
### Classe `WS2812Panel`
- **Rôle** :
  Représente le panneau LED de la fusée qui affiche les animations
---
### Classe `config`
- **Rôle** :
   Possède les informations de connection au site Web
---
### Classe `const`
- **Rôle** :
  Possède diverse constantes utilisées dans diverses classes
---
### Classe `LED`
- **Rôle** :
   Représente la petite LED sur la fusée qui s'allume vert quand le programme est initialisé
---
### Classe `Program`
- **Rôle** :
  Initialise les classes, et appelle certaines  méthodes (tick) dans loop pour qu'elles soient appelées à répétition (à une fréquence choisie) .
---
### Classe `Main`
- **Rôle** :
  Initialise program et appelle en loop sa méthode loop.
---
#Liens vers les autres documentations
 🚀 Utilisation et installation du projet
----------------------------------------

*   [Installation du projet](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/843/Documentation-installation-du-projet)
    
*   [Utilisation du code](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/858/Documentation-utilisation-du-code)
    
*   [Utilisation de la fusée](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/810/Guide-d'utilisation-fus%C3%A9e)
    

🔐 Sécurité et besoins
----------------------

*   [Guide de sécurité](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/804/Guide-de-s%C3%A9curit%C3%A9)
    
*   [Les besoins énergétiques](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/839/Besoins-%C3%A9nerg%C3%A9tiques)
    

🧠 Lexique et calculs
---------------------

*   [Lexique](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/856/Lexique)
    
*   [Conception de calculs pour le moteur](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/846/Conception_calcules_moteur)
    

🧪 Conception et fabrication
----------------------------

*   [Fabrication de la fusée à eau simple](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/852/Fabrication_fusee_a_eau_simple)
    
*   [Fabrication du réservoir moteur](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/850/Fabrication_reservoir_moteur)
    
*   [Assemblage de la tête de la fusée](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/849/Fabrication_assemblage_tete)
    
*   [Conception de la tête de la fusée et parachute](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/847/Conception_tete_fusee_parachute)
    

🧩 Schémas et circuits
----------------------

### PCB et connexions :

*   [Schéma PCB ESP32](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/787/Sch%C3%A9ma-PCB-ESP32)
    
*   [Schéma routage PCB_ESP32](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/796/Sch%C3%A9ma-routage-PCB_ESP32)
    
*   [PCB_ESP32 vue 3D](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/798/PCB_ESP32-vue-3D)
    
*   [Schéma routage PCB_Switch](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/807/Sch%C3%A9ma-routage-PCB_Switch)
    
*   [Schéma PCB commutateur](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/789/Sch%C3%A9ma-PCB-commutateur)
    
*   [PCB_SWITCH vue 3D](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/805/PCB_SWITCH-vue-3D)
    

### Autres schémas :

*   [Schéma de la fusée](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/808/Sch%C3%A9ma-fus%C3%A9e)
    
*   [Schéma connexions LEDS et servo](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/792/Sch%C3%A9ma-connexions-LEDS-et-servo)
    
*   [Schéma modules](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/791/Sch%C3%A9ma-modules)
    
*   [Plus de schémas](https://dev.azure.com/csf-dfc/Fusee/_wiki/wikis/Fusee.wiki/794/Sch%C3%A9ma-extras)