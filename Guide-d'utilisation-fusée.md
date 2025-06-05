Guide d'utilisation de la Fusée
===============================

**[Voir les liens vers les autres documentations](#Liens-vers-les-autres-documentations)**

##Introduction
------------

Bienvenue dans le guide d'utilisation de votre fusée ! Ce guide est destiné aux étudiants (15-17 ans), aux professeurs et aux passionnés d'aérospatiale.
 
Avant de commencer, veuillez consulter le **guide de sécurité** afin de vous assurer d'une utilisation sans risque.


## 1. Installation du code dans l'esp32
--------------------------
* Branchez l'ESP32 à votre ordinateur
* Allez sur le site : https://bluescreen-aerospace.github.io/FirmwareConfig/
* Choisissez la version la plus récente disponible
* Cliquez sur installer. L'ESP32 devrait maintenant être prêt pour la fusée.

## 2. Préparation de la Fusée
--------------------------

### 1.1  Remplissage du réservoir
 *   Remplissez **1/3 du réservoir** avec de l'eau.
### 1.2  Assemblage
   *   Fixez la **tête de la fusée** sur le corps de la fusée.
   *   Assurez-vous que la tête est bien fixée (avec des vis par exemple).
### 1.3  Installation du parachute
   *   Pliez soigneusement les deux parachutes.
   *   Placez-le dans le **compartiment réservé** (voir image ci-dessous) et maintenez le compartiment fermé.  
### 1.4  Activation du système
   *   Mettre l'interrupteur en marche pour verrouiller l'éjecteur (voir image ci-dessous).
   *   Attendez environ **1 minute** que la **lumière verte** s'allume (indiquant que la fusée est prête au lancement). Une fois la lumière verte allumée, vous pouvez arrêter de maintenir le compartiment.



## 3. Connexion au système de contrôle
-----------------------------------

### 2.1  Sur votre téléphone portable :
   *   Ouvrez les **paramètres Wi-Fi**.
   *   Connectez-vous au réseau **FuseeHotspot** avec le mot de passe **12345678**.
### 2.2  Une fois connecté :
   *   Ouvrez un **navigateur web**.
   *   Tapez l'adresse **192.168.4.1**.
###2.3 Faire la configuration
   * Sélectionnez les capteurs que vous voulez activer et cliquez sur le bouton suivant.
* Sélectionnez les types de données que vous voulez enregistrer et cliquez
sur le bouton enregistrer.


## 4. Lancement de la Fusée
------------------------
*   Remplir le réservoir d'air pressurisée avec un compresseur (max 100 psi).
   *   Si vous êtes prêt à lancer la fusée, cliquez sur le bouton **"Lancer enregistrement"**. Un décomptes de 10 secondes devrait s'afficher sur le panneau LED de la fusée.
*   À zéro secondes, appuyez sur l'interrupteur, tournez la clé et appuyez sur le bouton rouge.
*   La fusée est maintenant en vol !



## 5. Analyse des Données
----------------------
#### 1.  Extraction des données
   *   Ouvrez la **tête de la fusée** et retirez le **cerveau**.
   *   Retirez la **carte micro SD** du cerveau.
   *   Insérez la **carte micro SD** dans votre ordinateur

#### 2.  Accès aux données via GitHub
   *   Rendez-vous sur https://github.com/BlueScreen-AeroSpace/DIY_Water_Propeled_Rocket_Fusee_a_Eau.
   *   Cliquez sur **GraphWebsite**.
   *   Téléchargez le fichier **index.html**.
#### 3.  Affichage des données
   *   Ouvrez le fichier **index.html** (votre ordinateur doit être connecté à Internet).
   *   Une page web s'ouvrira.
   *   Cliquez sur le bouton **"Browse"** pour sélectionner votre fichier **.csv**. Les données s'afficheront sous forme de diagramme.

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