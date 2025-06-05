# Lexique

**[Voir les liens vers les autres documentations](#Liens-vers-les-autres-documentations)**

### ADXL345

Accéléromètre 3 axes numérique (I2C/SPI) capable de mesurer jusqu’à ±16 g. Utilisé pour détecter les mouvements, inclinaisons ou chocs dans les projets embarqués.

### Arduino

Plateforme open-source combinant cartes électroniques programmables et un environnement de développement (IDE) simple. Permet de créer facilement des objets interactifs en lisant des capteurs et en contrôlant des actionneurs (LEDs, moteurs, etc.). Idéale pour l’apprentissage, le prototypage et les projets DIY.

### BME280

Capteur de température, pression et humidité. Précis, compact, et compatible I2C/SPI. Fréquemment utilisé dans les stations météo ou projets environnementaux.

### Connecteurs à vis

Bornier où le fil (nu ou avec ferrule) est inséré et maintenu par une vis serrée, offrant une connexion fiable sans soudure, disponible en modules unipolaires ou barrière pour PCB ou panneau

###  D1 mini data logger shield RTC(DS1307) + microSD

Module pour D1 Mini combinant une horloge temps réel (DS1307) et un lecteur microSD. Permet d’enregistrer des données avec horodatage, même sans connexion internet.

### DS1307

Le DS1307 est un circuit RTC I2C basse consommation fournissant un calendrier complet (secondes, minutes, heures, jour, date, mois, année) en code BCD, 56 octets de SRAM alimentée par pile, avec compensation automatique des mois et basculement sur batterie de secours

### EPI

EPI (Équipement de Protection Individuelle) désigne tout matériel porté pour se protéger contre les risques au travail (ex. : gants, lunettes, casque).

### ESP32 

Microcontrôleur avec Wi-Fi et Bluetooth intégrés. Il dispose de deux cœurs, plusieurs entrées/sorties et supporte I2C, SPI, UART, etc. Idéal pour les projets connectés (IoT).

### Firmware

Le firmware est un logiciel intégré directement dans un appareil électronique pour contrôler son fonctionnement de base.

### I2C

Bus de communication série à deux fils (SDA et SCL) permettant de connecter plusieurs périphériques (capteurs, écrans, etc.) à un microcontrôleur en utilisant des adresses uniques. Idéal pour les échanges de données simples entre composants.

### Librairies

Les librairies sont des ensembles de fonctions ou de codes réutilisables qui facilitent le développement d’un programme en ajoutant des fonctionnalités déjà prêtes.

### LM2596

Régulateur abaisseur (buck converter) permettant de réduire une tension DC plus élevée (jusqu’à ~40 V) vers une tension plus basse (ex. 5 V ou 3,3 V). Utile pour alimenter des circuits sensibles à partir d’une source plus puissante.

### MG90S

Le MG90S est un microservo robuste avec engrenages métalliques, utilisé en robotique et modélisme. Il fonctionne entre 4,8 et 6 V et peut pivoter sur ~180° via un signal PWM. Compact et puissant (jusqu’à 2,2 kg·cm de couple), il est idéal pour les petits mécanismes mobiles ou les systèmes de déclenchement.

### PCB 

Un PCB (Printed Circuit Board) est une carte qui sert de support et de connexion électrique pour les composants d’un circuit électronique.

### PlatformIO

Environnement de développement intégré (IDE) moderne pour la programmation embarquée. Compatible avec de nombreuses cartes (Arduino, ESP32, STM32, etc.), il s'intègre à Visual Studio Code et offre des outils avancés comme la gestion automatique des bibliothèques, le débogage, les tests unitaires et le support multi-plateformes. Idéal pour des projets IoT ou embarqués complexes.

### SPI (Serial Peripheral Interface)  

Protocole de communication série synchrone à 4 fils : MOSI, MISO, SCLK et CS. Permet des échanges rapides en full-duplex entre un microcontrôleur (maître) et un ou plusieurs périphériques (esclaves). Chaque esclave est sélectionné individuellement via sa ligne CS. Plus rapide qu'I2C, mais nécessite plus de connexions.

### SS12D10

Interrupteur à glissière (slide switch) à 2 positions (ON-ON) avec 3 broches. Utilisé pour sélectionner une configuration ou activer/désactiver un circuit manuellement.

### Visual Studio Code

Éditeur de code gratuit et multiplateforme développé par Microsoft. Léger mais puissant, il offre la coloration syntaxique, la complétion intelligente (IntelliSense), le débogage intégré et la gestion Git. Personnalisable via des extensions, il prend en charge de nombreux langages et s'intègre parfaitement avec des outils comme PlatformIO pour le développement embarqué

### WS2812

LED RGB adressable intégrée dans un seul boîtier avec circuit de contrôle. Chaque LED peut être contrôlée individuellement via une seule broche de données. Parfait pour créer des effets lumineux dynamiques.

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
