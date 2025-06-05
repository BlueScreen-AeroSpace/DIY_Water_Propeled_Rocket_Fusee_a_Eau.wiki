# *Le "Markdown supported" d'azure ne supporte pas les tableaux, les .md devrons être ajouté au git manuellement. ce texte reste une référence.*

  
**[Voir les liens vers les autres documentations](#Liens-vers-les-autres-documentations)**
# Fabrication d'une fusée à eau intermédiaire :

---

# Conception des composants électronique

  

Maintenant que nos recherches pour le moteur de la fusée sont complétées, passons à la tête de la fusée.  

Cette section contiendra une composante clés de notre fusée :

- Le "**cerveau**" et ses composants électronique    

  
  

Dans ce document, nous allons suivre les étapes d'assemblages des composants électronique prés déterminées qui nous permetteron de contôler l'éjection des parachutes la prise de données télémétrique du lancement et leurs sauvegarde.

  

### ⚠️ **Note** :

Nous avons déjà fait le développement du code en concéquence des modules électronique que nous utilisons pour la fusée. Donc tout ajout ou non utilisation de modules électronique présent dans cette section amènera à une modification du code. Le code de la programmation des composants est toutefois écrit avec "**classe**" et suivant une structure logique qui permet de facilement modifier le code. Un minimum d'expérience en programmation embarqué (IoT) avec le language C++ est donc requis.

  

#### Matériel:

  

#### *Section à revoir*

  

- Microcontôleur ESP32

- Accéléromètre ADXL345

- Capteur température, pression, humidité BME280

- D1 mini data logger shield RTC(DS1307) + microSD

- Servo moteur MG90S

- Régulateur de tension LM2596

- 2 LEDs, rouge et verte

- 2 résistances 680 Ω

- 2 résistances 4.7k Ω

- Panneau de LED flexible 16 x 16 WS2812

- Interrupteur à glissière 1P2T SPDT 3 broches modèle: SS12D10

- Connecteurs de borniers à vis 2 broches pas de 5mm

- Connecteurs de borniers à vis 3 broches pas de 5mm

- Support pour batterie 9v

- Connecteurs 2 fils

- Connecteurs 3 fils

- Fils électrique 22awg de couleurs différents au besoins

- PCB "custom" Interrupteur

- PCB "custom" ESP32

  

---

---

  

## Description et utilité des pièces

  

La section suivante est une liste descriptive de tout les composants électronique utilisés. Si vous connaissez et comprenez déjà l'utilité de chaque pièce vous pouvez passer à la section modification et assemblage des composants.

  

**cliquez ici -> [Voir la section Assemblage et modification](#assemblage)**

  

---

  

#### 🔧 ESP32 – Microcontrôleur Wi-Fi + Bluetooth

**L’ESP32** est un microcontrôleur à faible consommation d’énergie, très puissant, fabriqué par Espressif Systems. Il succède au célèbre ESP8266 et se distingue par des capacités sans fil améliorées et une puissance de calcul supérieure, ce qui le rend idéal pour des projets IoT (Internet of Things), de domotique, de robotique, etc.

  

#### ⚙️ Caractéristiques principales

  

| Fonction            | Détail |

|---------------------|--------|

| **Processeur**       | Dual-core **Xtensa LX6** jusqu’à **240 MHz** |

| **Mémoire**          | SRAM intégrée (généralement 520 Ko) + support externe (PSRAM/Flash) |

| **Connectivité**     | **Wi-Fi 802.11 b/g/n** + **Bluetooth 4.2 BR/EDR + BLE** |

| **GPIO**             | Jusqu’à **36 broches GPIO**, PWM, ADC, DAC, SPI, I2C, UART, etc. |

| **Capteurs intégrés**| Capteur Hall, capteur de température |

| **Cryptographie**    | Accélération matérielle pour **AES**, **SHA**, **RSA**, etc. |

| **Consommation**     | Plusieurs modes de veille (deep sleep, light sleep) pour économiser de l’énergie |

| **Tension d’alimentation** | 3.0 à 3.6 V (3.3 V typique) |

  

#### 🧠 Avantages de l’ESP32

  

- Intègre **Wi-Fi + Bluetooth** (idéal pour les objets connectés)

- Très **polyvalent** : peut faire tourner du code C/C++ avec l’IDE Arduino, ou même MicroPython

- Dispose de **capacités en temps réel**

- **Faible coût** pour de hautes performances

- Excellente communauté et support (docs, tutos, librairies)

  

![MCU_ESP32](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/esp32.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

### 🎯 ADXL345 – Accéléromètre 3 axes numérique

  

L’**ADXL345** est un accéléromètre **3 axes** à **faible consommation** et **haute résolution** (13 bits), fabriqué par **Analog Devices**. Il est couramment utilisé dans des projets embarqués pour mesurer l’accélération, détecter les chocs, l'inclinaison, ou même pour la navigation inertielle.

  

#### ⚙️ Caractéristiques principales

  

| Fonction               | Détail |

|------------------------|--------|

| **Axes**               | 3 axes (X, Y, Z) |

| **Résolution**         | 13 bits |

| **Plage de mesure**    | ±2g, ±4g, ±8g, ±16g |

| **Interface**          | I²C (jusqu’à 400 kHz) ou SPI (jusqu’à 5 MHz) |

| **Tension d'alim.**    | 2.0 V à 3.6 V (typiquement 3.3 V) |

| **Consommation**       | ~23 µA en mode mesure |

| **Sortie**             | Données numériques 16 bits |

| **Taux d’échantillonnage** | Jusqu’à 3200 Hz |

| **Détection**          | Détection de chute libre, mouvement, inactivité |

| **Dimensions**         | 3 mm × 5 mm × 1 mm (LFCSP)

  

#### 🧠 Avantages du capteur ADXL345

  

- Très compact et léger

- Communication numérique facile (I2C ou SPI)

- Peut détecter les **inclinaisons, mouvements, chutes**

- Large plage de mesure et taux d’échantillonnage élevé

- Très faible consommation – idéal pour systèmes portables

  

![ADXL345](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/ADXL345.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

### 🌡️ BME280 – Capteur Température, Pression et Humidité

  

Le **BME280** est un capteur environnemental compact et polyvalent développé par **Bosch Sensortec**, capable de mesurer **la température**, **l’humidité relative** et **la pression atmosphérique** avec une grande précision. Il est idéal pour les projets météo, l'altimétrie ou l'automatisation domestique.

  

#### ⚙️ Caractéristiques principales

  

| Fonction                  | Détail |

|---------------------------|--------|

| **Mesure de température** | -40 °C à +85 °C, précision ±1.0 °C |

| **Mesure d’humidité**     | 0 % à 100 %, précision ±3 % HR |

| **Mesure de pression**    | 300 hPa à 1100 hPa, précision ±1 hPa |

| **Interfaces**            | I2C (jusqu’à 3.4 MHz) |

| **Tension d'alimentation**| 1.71 V à 3.6 V (typiquement 3.3 V) |

| **Consommation**          | ~0.1 µA en mode veille, ~3.6 µA en mode normal |

| **Temps de réponse**      | < 1 seconde pour tous les capteurs |

| **Dimensions**            | 2.5 mm × 2.5 mm × 0.93 mm (LGA)

  
  

#### 🧠 Avantages du capteur BME280

  

- Réunit **3 capteurs en 1 seul module**

- Haute précision et stabilité à long terme

- Compatible avec microcontrôleurs comme **ESP32, Arduino, STM32**

- Faible consommation énergétique → idéal pour IoT et capteurs sans fil

- Lecture facile via bibliothèques disponibles (Adafruit, Bosch)

  

![BME280](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/BME280.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 🛠️ D1 Data Logger Shield – RTC DS1307 + Micro SD

  

Le **D1 Data Logger Shield** est une carte d’extension conçue pour les cartes **ESP8266 D1 Mini**. Elle combine deux fonctionnalités essentielles pour les projets de **journalisation de données (data logging)** : une **carte microSD** pour stocker les données et une **horloge temps réel (RTC)** DS1307 pour enregistrer les événements avec une horodatation précise.

  

#### ⚙️ Caractéristiques principales

  

| Fonction                    | Détail |

|-----------------------------|--------|

| **Compatibilité**           | ESP32 (via câblage manuel) |

| **Stockage**                | Lecteur de **carte microSD** (interface SPI) |

| **RTC**                     | **DS1307** (interface I2C), horloge temps réel |

| **Horodatage**              | Précision en secondes, minutes, heures, date complète |

| **Sauvegarde RTC**          | Pile bouton CR1220 (non incluse) pour garder l'heure sans alimentation |

| **Alimentation**            | 3.3 V (via D1 Mini), 5 v et pile 3V pour RTC |

| **Interface SD**            | Broches SPI (D5, D6, D7, D8 typiquement sur D1 Mini) |

| **Interface RTC**           | Broches I2C (D1 = SDA, D2 = SCL) |

| **Format**                  | Shield à empiler directement sur D1 Mini |

  

#### 🧠 Avantages du module

  

- **2 fonctionnalités essentielles combinées** : stockage + horodatage

- Facile à utiliser avec des bibliothèques Arduino (SD, RTClib, etc.)

- Supporte la **journalisation de capteurs**, mesures environnementales, etc.

- Format **empilable** pratique pour les projets compacts

- Idéal pour projets **autonomes** ou **connectés (IoT)** nécessitant une trace locale

  

![DataLoggerShield](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/D1MiniDataLoggerShieldFaceBatterie.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0) ![DataLoggerShield](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/D1MiniDataLoggerShieldFaceSD.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### ⚡ LM2596 – Régulateur de tension abaisseur (buck converter)

  

Le **LM2596** est un **régulateur de tension abaisseur** (buck) à **commutation**, très populaire pour alimenter des circuits en **3.3 V**, **5 V**, ou autres, à partir d’une source plus élevée (ex. 9 ou 12 V). Il offre un bon rendement, est facile à intégrer, et est souvent disponible sous forme de module prêt à l'emploi.

  

#### ⚙️ Caractéristiques principales

  

| Fonction                    | Détail |

|-----------------------------|--------|

| **Type**                    | Régulateur à découpage (buck converter) |

| **Tension d’entrée**        | 4.5 V à 40 V |

| **Tension de sortie**       | Réglable : 1.23 V à 37 V (selon modèle) |

| **Courant de sortie**       | Jusqu’à 2 A (standard), 3 A (avec refroidissement) |

| **Rendement**               | Jusqu’à 75–90 % (selon charge et tension) |

| **Fréquence de commutation**| 150 kHz |

| **Protection**              | Surchauffe, surintensité (selon module) |

| **Type de sortie**          | Continue (DC) et régulée |

| **Refroidissement**         | Radiateur possible pour charges élevées |

| **Format module**           | Bornes à vis ou broches + potentiomètre de réglage

  

#### 🧠 Avantages du LM2596

  

- Très bon **rendement énergétique** par rapport aux régulateurs linéaires (type 7805)

- Format **compact** et souvent livré en **module prêt à l’emploi**

- Tension de sortie **facilement ajustable** avec un potentiomètre

- Idéal pour **alimenter un ESP32, Arduino, capteurs, servomoteurs**, etc.

- **Protège les composants sensibles** contre les surtensions

  

![Step_DownLS2596](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/LS2596.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 🎚️ Interrupteur à glissière SS12D10 – SPDT 1P2T

  

Le **SS12D10** est un **interrupteur à glissière** à **3 broches**, de type **SPDT (Single Pole Double Throw)**, aussi appelé **1P2T (1 pôle, 2 positions)**. Il permet de **basculer un signal entre deux sorties**, ou **activer/désactiver un circuit**.

  

#### ⚙️ Caractéristiques

  

| Fonction               | Détail |

|------------------------|--------|

| **Type**               | Interrupteur glissière SPDT (1P2T) |

| **Modèle**             | SS12D10  |

| **Nombre de broches**  | 3 |

| **Positions**          | 2 (ON-ON) |

| **Tension max**        | Jusqu’à 50 V DC (selon modèle) |

| **Courant max**        | Environ 0.5–1 A |

| **Format**             | Montage sur PCB (traversant) |

| **Dimensions**         | Compact (≈ 13 x 5 x 6 mm)

  

#### 🧠 Utilisation typique

  

- Sélection de mode (ex: ON/ON, canal A / canal B)

- Mise en/hors tension d’un circuit

- Contrôle simple de logiques numériques (HIGH/LOW)

  

![Interrupteur](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Interrupteur.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 🔌 Connecteurs à vis – 2 ou 3 broches, pas 5 mm

  

Les **borniers à vis** sont des connecteurs permettant de fixer solidement des fils électriques sans soudure, à l’aide d’un tournevis. Disponibles en **2 ou 3 broches**, ils sont idéals pour des connexions d'alimentation, de capteurs ou d’éléments modulaires.

  

#### ⚙️ Caractéristiques communes

  

| Fonction               | Détail |

|------------------------|--------|

| **Type**               | Connecteur à vis |

| **Nombre de broches**  | 2 ou 3 |

| **Pas**                | 5.0 mm (standard pour PCB) |

| **Tension max**        | ~250 V (selon fabricant) |

| **Courant max**        | 10–15 A typique |

| **Montage**            | Traversant (sur PCB) |

| **Fixation fil**       | Par vis

  

#### 🧠 Utilisations typiques

  

- Connexions **d’alimentation** (12V, 5V, GND)

- Relais, moteurs, LED haute puissance

- Modules détachables ou interchangeables

- Connexions **temporaires ou fiables** sans soudure

  

![BorniersVis](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/BornierVis.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 💡 LEDs standard 3 mm – Rouge & Verte

  

Les **LEDs rouges et vertes 3 mm** sont des diodes électroluminescentes classiques utilisées pour l’indication d’état, la signalisation ou les tests. Faciles à intégrer sur breadboard ou PCB, elles sont économiques et fiables.

  

#### ⚙️ Caractéristiques

  

| Paramètre            | Rouge         | Verte         |

|----------------------|---------------|---------------|

| **Diamètre**         | 3 mm          | 3 mm          |

| **Tension directe**  | ~1.8 – 2.2 V   | ~2.0 – 2.4 V   |

| **Courant typique**  | 10 – 20 mA     | 10 – 20 mA     |

| **Polarité**         | Anode (+ longue) / Cathode (- courte) |

| **Montage**          | Traversant (THT) |

  

#### 🧠 Utilisations

  

- Indicateurs d’état (alimentation, activité)

- Tests logiques (HIGH/LOW)

- Tableaux de bord, alarmes, signalétique

  

![LEDs](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Led_R_G.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 🧩 Panneau LED WS2812 – 16×16 RGB

  

Le **WS2812 16×16** est une **matrice de 256 LEDs RGB adressables individuellement**, disposées en carré (16 lignes × 16 colonnes). Chaque LED intègre une puce de contrôle, ce qui permet de modifier **individuellement la couleur et l’intensité** via une seule broche de données.

  

#### ⚙️ Caractéristiques

  

| Spécification          | Valeur |

|------------------------|--------|

| **Dimensions**         | ~160 mm × 160 mm |

| **Nombre de LEDs**     | 256 (16×16) |

| **Type de LED**        | WS2812B (RGB + contrôleur intégré) |

| **Alimentation**       | 5 V DC |

| **Consommation**       | Jusqu’à 15 A max (si toutes les LEDs sont blanches à pleine puissance) |

| **Contrôle**           | 1 fil (Data In) via microcontrôleur (ESP32, Arduino, etc.) |

| **Protocole**          | Communication série à haute vitesse |

| **Sens de propagation**| Zig-zag ou ligne par ligne selon modèle |

| **Compatibilité**      | NeoPixel (Adafruit), FastLED, etc.

  

#### 🧠 Utilisations typiques

  

- Affichages graphiques basse résolution (lettres, formes, animations)

- Horloges ou panneaux lumineux dynamiques

- Signalétique animée (texte défilant, indicateurs visuels)

- Projets artistiques, cosplay lumineux, rétro-gaming

- Effets d’ambiance en domotique ou événements

  

![LEDs_WS2812](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/LED_WS2812.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 🔩 Résistances – 680 Ω & 4.7 kΩ

  

Les résistances sont des composants passifs essentiels pour **limiter le courant**, **diviser la tension**, ou établir des **références logiques**. Les modèles **680 Ω** et **4.7 kΩ** sont particulièrement courants en électronique.

  

#### ⚙️ Caractéristiques typiques

  

| Caractéristique       | 680 Ω           | 4.7 kΩ         |

|-----------------------|-----------------|----------------|

| **Tolérance**         | ±5 % (code couleur Or) |

| **Puissance**         | ¼ W (standard)   | ¼ W (standard) |

| **Type**              | Carbone ou métal (traversant) |

| **Applications**      | Limitation de courant LED, pull-down, filtrage | Pull-up I2C, diviseur de tension, détection logique |

  

#### 🎨 Code couleur

  

| Valeur     | Code couleur             |

|------------|--------------------------|

| **680 Ω**  | Bleu – Gris – Marron – Or |

| **4.7 kΩ** | Jaune – Violet – Rouge – Or |

  

#### 🧠 Utilisations courantes

  

- **680 Ω** : Limitation de courant pour LED (~2 V LED avec 5 V)

- **4.7 kΩ** : Résistance de **pull-up/pull-down** (notamment en I2C)

  

![Resistance](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Res680.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)    ![Resistance](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Res4.7k.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### ⚙️ Servo moteur MG90S

  

Le **MG90S** est un **micro servo moteur** à engrenages métalliques, très populaire pour les projets robotiques, de contrôle de mouvement, ou de modélisme. Il offre une bonne précision et une robustesse accrue par rapport aux servos à engrenages plastiques (comme le SG90).

  

#### ⚙️ Caractéristiques

  

| Spécification          | Valeur |

|------------------------|--------|

| **Type**               | Servo moteur analogique |

| **Tension d’alim.**    | 4.8 – 6.0 V DC |

| **Couple**             | ~1.8 kg·cm à 4.8V, ~2.2 kg·cm à 6V |

| **Vitesse**            | ~0.1 s/60° à 4.8 V |

| **Plage de rotation**  | Environ 180° (contrôlé par PWM) |

| **Poids**              | ~13 g |

| **Matériaux**          | Boîtier plastique, **engrenages métal** |

| **Connectique**        | 3 fils : Signal (orange), Vcc (rouge), GND (marron)

  

#### 🎮 Contrôle

  

- Signal PWM :

  - ~1 ms = 0°

  - ~1.5 ms = 90°

  - ~2 ms = 180°

- Fréquence : ~50 Hz (20 ms entre chaque impulsion)

  

#### 🧠 Utilisations

  

- Bras robotiques, volets, petits mécanismes

- Orientation de capteurs ou caméras

- Systèmes interactifs (ouverture, verrouillage, etc.)

- Projets Arduino/ESP32/Raspberry Pi

  

![ServoMoteur](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/ServoMG90S.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 🔌 Fils de couleurs & connecteurs enclenchables 2–3 fils – 22 AWG

  

Les **fils 22 AWG avec connecteurs enclenchables** (type JST, XH, etc.) sont utilisés pour des connexions fiables et durables. Le connecteur s’insère dans un boîtier en plastique avec verrouillage mécanique ("clic") pour éviter tout débranchement accidentel.

  
  

#### ⚙️ Caractéristiques

  

| Spécification            | Détail |

|--------------------------|--------|

| **Type de connecteur**   | JST (PH, XH), Molex, compatibles Arduino, servo, batterie |

| **Broches**              | 2 ou 3 fils (souvent en ligne) |

| **Calibre des fils**     | 22 AWG (≈0.64 mm), multibrins, souples |

| **Isolation**            | PVC, résistante à la chaleur |

| **Couleurs courantes**   | Rouge (Vcc), noir (GND), jaune/blanc (signal) |

| **Longueurs typiques**   | 10 à 30 cm |

| **Système de verrouillage** | Mécanique (clip audible et ressenti tactile) |

| **Connexion**            | Femelle + boîtier encliquetable / broche mâle sur module ou carte |

  
  

#### 🧠 Utilisations typiques

  

- Alimentation de modules (ex. BME280, servos, LEDs)

- Connexion sécurisée de capteurs, moteurs, horloges RTC (DS1307)

- Systèmes embarqués ou mobiles (évite les déconnexions accidentelles)

- Modules remplaçables dans des montages robustes

  

![Fils](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/filsCouleurs.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0) ![Connecteurs](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/FilsConn.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 🔋 Support de batterie 9V avec fils 22 AWG

  

Le **support pour pile 9V** permet de connecter facilement une alimentation mobile à un montage électronique. Il est muni de **deux fils 22 AWG** (rouge et noir) déjà soudés, ce qui facilite l’intégration dans un circuit via bornier, breadboard ou soudure directe.

  
  

#### ⚙️ Caractéristiques

  

| Spécification            | Détail |

|--------------------------|--------|

| **Type de pile**         | 9V standard (PP3, 6LR61) |

| **Type de support**      | Boîtier plastique rigide avec clip à pression |

| **Calibre des fils**     | 22 AWG, multibrins, pré-dénudés |

| **Longueur des fils**    | ~10–15 cm |

| **Couleur des fils**     | Rouge (Vcc), Noir (GND) |

| **Connexion**            | Bornier à vis, breadboard ou soudure |

| **Tension typique**      | 9V (non régulée) |

| **Fixation**             | Peut être collé, vissé ou inséré dans un boîtier personnalisé |

  
  

## 🧠 Utilisations typiques

  

- Alimentation autonome de petits projets (ESP32, capteurs, servos)

- Prototypage rapide sans alimentation externe

- Tests de modules sur breadboard

- Projets portables alimentés par pile

  

![Support_9v](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/SupportBatt9v.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 🧩 PCB personnalisés – Intégration modules & composants

  

Nous avons conçu deux circuits imprimés (PCB) via [EasyEDA.com](https://easyeda.com), avec fabrication par **JLC3DP**, pour solidement monter et interconnecter tous les composants. Cette approche offre à la fois **fiabilité**, **modularité** et **esthétique professionnelle**.

  

#### 🖼️ Vue d’ensemble des deux PCB

  

#### 🔹 PCB 1 : Interface LED + interrupteur

  

| Élément intégré                       | Détail |

|---------------------------------------|--------|

| **Bornier à vis 2 broches**           | Connexions données pour les LEDs |

| **Bornier à vis 3 broches**           | GND commun + source + retour de l’interrupteur |

| **LED rouge "ON"**                    | Indique que le circuit est alimenté |

| **LED verte "OK"**                    | Confirme l'état opérationnel des classes du code |

| **Interrupteur 1P2T SPDT 3 broches**  | Interrupteur principale pour la mise sous tension du PCB principale et l'ESP32    |

  
  

#### 🔹 PCB 2 : Interface ESP32 + modules capteurs

  

| Élément intégré             | Détail |

|-----------------------------|--------|

| **Support ESP32**           | Connecteurs femelle traversants (longs) pour accès aux broches restantes |

| **Connecteurs modules**     | Pour ADXL345, BME280, D1 Mini Data Logger Shield |

| **Barre de distribution**   | VCC, GND, 5V, GND, SCL, SDA, SCLK, MISO, MOSI |

| **Résistances 4.7kΩ**       | Pull-up pour SCL/SDA (bus I2C) |

| **Résistances 680Ω**        | LEDs interrupteur |

| **Bornier alimentation**    | Entrée du LM2596 via interrupteur, distribution vers servo et matrice WS2812 |

  
  

#### ✅ Avantages des PCB personnalisés

  

| Avantage                        | Description |

|---------------------------------|-------------|

| **Fiabilité électrique**        | Réduction des faux contacts, soudures permanentes |

| **Organisation claire**         | Câblage propre et logique, repérage facile |

| **Gain d’espace**               | Intégration compacte et modulaire |

| **Réutilisation des broches**   | Broches ESP32 toujours accessibles (connecteurs traversants) |

| **Esthétique professionnelle**  | Présentation soignée et rigide |

| **Maintenance simplifiée**      | Connexions standardisées (bornier, header) |

| **Adapté à ton projet**         | Conception  **exact de ce qu’il nous faut**, rien de superflu |

  
  

#### 🛠️ Plateforme utilisée

  

- **Conception** : [EasyEDA.com](https://easyeda.com) (éditeur en ligne simple et puissant)

- **Fabrication** : **JLC3DP** (partenaire de easyeda, assemblage et livraison rapide)

- **Montage** : par soudure à la main ou soudure à la vague selon complexité

  
  

#### 🧠 Pourquoi c’est un excellent choix

  

Créer vos propres PCB vous assure un **contrôle total sur le câblage, l’électronique, et l’ergonomie** du montage. Cela **simplifie les tests, la maintenance, et l’évolutivité** de votre projet. Et surtout, ça démontre une **maîtrise avancée de la chaîne complète** : conception, fabrication, intégration.

  

![PCB_Custom](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PCB_Custom.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

La plateforme **[EasyEDA.com](https://easyeda.com)** permet de consevoir facilement des circuits imprimés et de les commander en lignes. Les outils comprennent des "headers" déjà conçu par la communauté et réutilisable pour tout les projets. Les connexions de tout les composants utilisés se retrouve dans les bibliotèques disponible à tous.

  

Plusieurs outils sont disponibles et la conceptions nous permet aussi de générer des images pour la documentaion

  

**Schémas électronique des composants:**

  

- Header ESP32

![Header_ESP32](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Schema_PCB_1_ESP32.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

- Schéma PCB Interrupteur

![Interrupteur](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Schema_PCB_2_Switch.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

- Schéma des modules, headers

![Header_Modules](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Schema_Modules.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

- Schéma de la barre de connexions

![Header_connexions](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Schema_Connexions_LEDs_Servo.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

- Schéma des connexions en extras

![Header_extras](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Schema_Extras.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

**Vue des chemins électriques imprimés**

  

![PCB_Interrupteur](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PCB_Switch.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)  ![PCB_ESP32](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Schema_Routes_PCBs.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

**Vue 3D des PBCs**

  

![PCB_Interrupteur_3D](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PCB_Switch_3D.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)  ![PCB_ESP32_3D](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PCB_ESP32_3D.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  
  

---

---

  

# Plan de travail

  

Vous allez devoir faire plusieurs opérations comme:

- Couper des fils

- Assembler les composants

- Modifier des composants

- Soudez des fils, borniers, interrupteur et LED...

  

Trouvez un bon emplacement pour travailler. Préparez les outils à l'avance sera aussi un bon plan pour éviter de vous chercher et pour accomplir les traveaux dans un temps respectable.

  

Voici un exemple des outils à utiliser pour l'assemblages des composants électronique:

  

![PlanTravail](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PlanOutilsTravail.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

#### Outils à prévoir

  

- Fer à souder

- Petit ventilateur pour éloigner les fumées de soudage

- Matelas en caoutchouc ou "self healing mat"

- Troisième main pour grand assemblage et troisième main à pinces crocodille.

- Alchool pour nettoyage avec une brosse à dent

- Fibre de cuivre pour nettoyer le fer à souder

- Fils à souder

- Flux

- Gabarit pour la profondeur d'assemblage des LED (facultatif mais utile)

- Gabarit pour le pliage des pattes des résistances (facultatif mais utile)

- Bloc de mousse pour placer les petites pièces à souder (résistances, LEDS)

- Pince à long bec

- Pince à couper

- Dénudeur à fils

- Petit tourne-vis

- Multimètre pour vérifier la qualité des LED, résistances, la qualité des soudures et les bon assemblages en général

- Ruban à cacher (peinture) pratique pour positionner et retenir les pièces à souder

- Ruban isolant électrique

- Lampe et loupe au besoin

  

---

  

<h1 id="assemblage">Assemblage des composants et modifications à apporter</h1>

  

#### Avant de procéder à l'assemblage, Quelques modifications sont à faire.

  

#### 1- Le module DS1307 (D1 mini data logger shield RTC + micro SD)

  

Le module est prévue pour éviter de bruler ses composants électronique en ajoutant une résistance et une diode. Le but est d'éviter l'invertion de polarité de la batterie. Cette capacité vient avec un prix. Malheureusement la batterie **CR1220** se vide rapidement voir en quelques jours. Normalement se type de module n'a besoin de sa batterie que pour conserver la date avec un cristal comme une montre. Pour augmenter la longévité de la batterie, une opération est possible.

  

Sur la face du côté de la batterie utilisez un fer à souder pour retirer la résistance et diode indiqué sur l'image suivante. Avec le fer à température de soudage (350°C) alternez rapidement entre les 2 côtés des composants avec une légère pression transversalle. une fois la température de fusion de l'étain atteinte, le composant se délogera.

  

![ModsClockDS1307](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/ModsClockDS1307.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

### ⚠️ **Note** :

Une fois cette protection contre l'invertion de polarité enlevé **faites très attention de placer le batterie dans le bon sens soit le** "**+**" **vers le haut**. Sinon le module DS1307 deviendra inutilisable.

  

Avec cette modification, La batterie se retrouvera avec une durée de vie se comptant en années!  

  

Pour plus de renseignements au sujet de se module, voici la source d'information utilisée à se sujet ainsi qu'au code relié à son utilisation:

  

#### [www.instructables.com](https://www.instructables.com/Using-the-Wifi-D1-Mini-Real-time-Clock-and-Logger/)

  

---

  

#### 2- Le panneau de LED WS2812

  

Puisque nous n'utilisons qu'un seul panneau de 16 x 16, des connections en trop peuvent être retirées. Utilisez simplement un fer à souder et retirez doucement les fils avec des pinces.

  

- Placez le panneau sur le revert pour voir les notes écrites dans le bon sens.

  

- La connexion du haut sert à connecter des panneaux en série, en envoyant les données vers les autres panneaux (DOUT), elle peut être retirée.

  

- La connexion du centre est utilisé pour ajouter du courant lorsque plusieurs panneaux sont connecté en série, elle peut être retirée.

  

- La connexion du bas représente le courant 5v (rouge), le ground (vert), et les données entrantes (DIN blanc). Elles peuvent être remplacées par des connecteurs plus grand au besoin comme l'image suivante où maintenant le 5v est rouge, le ground est noir et les données sont jaunes.

  

### ⚠️ **Note** :

Si vous changez les fils de connexions, assurez vous de souder en place les bonnes couleurs de fils selon les normes. Assurez vous aussi d'utiliser la bonne connexion qui va avec celle installée sur le panneau. Un changement de couleur peut mener à la confusion et rendre le WS2812 inutilisable.

  

![WS2812_Connecxions](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/ModsWS2812.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

#### 3- Le servo moteur MG90S

  

Le servo en tant que composant n'est pas à modifier, seulement ses fils. Ils sont trop court et doivent traverser complètement la tête de la fusée. Nous allons donc les allonger et ajouter un connecteur compatible à ceux installé sur le PCB du "cerveau".

  

**Identifiez les couleurs des fils et leur fonction**

  

- Rouge : courant 5 v

- Brun : ground

- Jaune : données

  

**Actions à apporter**

  

- Mesurez la quantité de fils nécéssaire. Utilisez un rouge, un noir et un jaune.

- Couper le connecteur du servo moteur. **Seulement** le connecteur en conservant le plus de fils possible.

- Ne faites pas simplement un assemblage "twisté", tournez les fils et soudez les avec une goute d'étain. Faites un travail propre, solide et durable.

- À l'autre extrémité des fils, soudez un connecteur compatible à celui qui sera assemblé sur le PCB de l'ESP32.

- Isolez les soudures avec du ruban électrique. N'utiliser que du vrai ruban offrant une bonne isolation électrique.

  

### ⚠️ **Note** :

Assurez vous de souder en place les bonnes couleurs de fils selon les normes. Assurez vous aussi d'utiliser la bonne connexion sur l'ESP32 qui va avec celle soudé sur l'extention des fils du servo moteur. Un changement de couleur peut mener à la confusion et rendre le servo moteur inutilisable.

  

---

  

### Souder les borniers sur les modules BME280, ADXL345 et D1 Data Logger Shield – RTC DS1307 + Micro SD

  

- Pour un bon support utilisez une troisième main.

- Assurez vous de souder les borniers du bon côté des modules.

- Observez bien l'orientation des modules monté sur les images suivantes

  

![BME280Soud](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/BME280Soud.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0) ![ADXL345Soud](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/ADXL345Soud.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0) ![ShieldSD_DS1307Soud](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/ShieldSD_DS1307Soud.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

### ⚠️ **Note** :

Pour les BME280 et ADXL345, utilisez des borniers mâle et pour le D1 Data Logger Shield – RTC DS1307 + Micro SD utilisez des borniers femelle long. Portez une attention particuliaire au sens des borniers.

Si les borniers sont instalés à l'envers, **les modules seront inutilisable et riquent même de bruler!**

  

---

  

### Assemblage du PCB de l'interrupteur

  

Préparez les composants suivant:

- LED rouge

- LED verte

- Bornier à vis 2 pattes

- Bornier à vis 3 pattes

- Interrupteur à glissière SS12D10 – SPDT 1P2T

  

Placez le PCB solidement dans une troisième main

- Placez et soudez les LEDs

- LED verte vers le haut

- LED rouge vers le bas

  

![AssemblageLED](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/AssLeds.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

- Placez et soudez les borniers à vis dans les emplacement prévus. **Attention de placer les ouvertures vers l'extérieur!**

- Placez et souder l'interrupteur. Il n'y a pas d'orientation spécifique

  

Les borniers à vis et l'interupteur ont des pattes larges, ajouter du flux sur les pattes avant la soudure évitera des problèmes de soudage.

  

![AssemblageBorniers](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/AssSwitch2.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0) ![AssemblageInterrupteur](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/AssSwitch.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

### Assemblage de l'interrupteur avec le support à batterie et le module LM2596

  

Passons à l'assemblage de l'alimentation principale.

Pour faciliter l'assemblage il est possible de souder des borniers à vis à une patte sur les bornes du module LM2596.

  

![LM2596_Borniers](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/LM2596_Borniers.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

- Si le support de batterie 9v a une connection, on doit la couper.

- Assemblez le fil noir (-) du support de batterie à la borne "IN-" du module LM2596

- Souderle fil rouge (+) au fils rouge d'un connecteur femelle à 2 fils.

- Assemblez le fil noir de se connecteur à la borne "IN+"

- Cette connexion comprend maintenant 2 fils relié au + de la batterie et servira d'interrupteur.

- Depuis l'interrupteur, assemblez le connecteur mâle. Pour suivre la norme, le + de la batterie devrait se retrouver sur la borne SRC (source) du pbc de l'interrupteur car cette borne est relié à la patte du centre de l'interrupteur à glissière SS12D10. l'autre fils ira donc sur la borne RET (retour). L'interrupteur peut maintenant fermer le circuit.

- Assembler un fils rouge et noir assés long aux bornes OUT- et OUT+ de LM2596 pour rejoindre la barre de connexion (borniers à vis) du PCB de l'ESP32.

  

![PCB_Barre_Connex](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PBC_Barre_Connex.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

- Au besoin prévoir plus long de fils entre le support de la batterie et le LM2596 pour le noir (-), ainsi qu'entre le pcb de l'iterrupteur, le support de la batterie et le LM2596 pour le rouge (+).

  

Après avoir suivit ses instructions vous devriez avoir un résultat semblable à l'image suivante.

  

### ⚠️ **Note** :

L'image suivante n'est qu'une référence graphique et ne reflèt pas un assemblage exacte!

  

![AssInterrupteur](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Montage_batt9v_Lm2596_PCB_Interrupteurjpg.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

---

  

### Assemblage du PCB de l'ESP32

  

Placez le PCB de l'ESP32 dans la troisìème main

  

![PCB3iemeMain](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PCB3iemeMain.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

Commencez par positionner les bonnes résistances aux endroits indiqués

  

![PCBResistances](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PCB_Resistors.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

Fixez avec du ruban, retourner le PCB et les souder

  

![SoudResistances](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PCB_Resistors3.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

Placer les borniers des modules aux endroits prévus et les fixer avec du ruban. Pour les bornier du D1 Data Logger Shield, utilisez le module pour un bon alignement.

  

![BorniersDataLogger](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PCB_D1ShieldClock.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0) ![PlacerBorniersModules](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Borniers.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

### ⚠️ **Note** :

Une erreur s'est produite lors de notre assemblage... Le bornier de l'ADXL345 devrait être positionner à plat, par rapport à l'axe vertical, pointant vers le haut. Cette modification a pour but de placer se senseur dans le bon axe puisqu'il mesure les accélération dans les axes "**x**" (gauche, droit), "**y**" (avant, arrière), et le plus important "**z**" (vertical). Nous voulions éviter d'avoir à modifer le code pour inverser les axes "**y**" et "**z**" et garantir une bonne lecture des données.

  

L'ADXL345 devrait se trouver dans cette position. Vous pouvez modifier un bornier femelle à longues pattes pour le repositionner ou, au choix, plier directement les pattes du bornier de l'ADXL345 et le souder directement au PCB.

  

![ADXL_Bon_Axe](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/ADXL_Bon_Axe.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

![ADXL_Axes](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/ADXL345_Axes.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

Pour Vous aider à bien positionner les borniers, soudez seulement les pattes aux extrémités. De cette manière, les borniers restent assés flexible pour corriger leur orientation:

  

![SoudBorniers2Points](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Borniers2.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0) ![SoudBorniers2Points](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/PCB_D1ShieldClock2.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)


  
  

Placer les borniers à vis pour créer la barre de connexions:

  

![BarreConnexions](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/Connecteurs.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

Une fois tout bien fixé, procédez au soudage!

  

![SoudBorniersConnexions](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/SoudConnecteurs.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

Placez les borniers à longues patte pour la connextion entre le PCB et l'ESP32 et procédez aux mêmes étapes précédentes. L'ESP32 peu lui aussi vous aider à positionner les borniers.

  

Félicitation! Votre montage électronique est terminé!

  

![MontageFinal](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/AssFinal.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0) ![MontageFinal](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesElectro/AssFinal2.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

### ⚠️ **Note** :

Il est possible, si vous désirez simplifier le montage, de souder directement les modules au PCB sans utiliser de borniers. Mais en procédant de cette manière, si un module surchauffe au soudage ou est placer dans le mauvais sense, vous allez devoir procéder au désoudage de celle ci et se travail n'est pas des plus facile et vous allez devoir vous assurer d'un bon netoyage avant de resouder le composant.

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