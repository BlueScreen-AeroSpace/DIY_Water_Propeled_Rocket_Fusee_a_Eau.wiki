# Fabrication d'une fusée à eau intermédiaire :

---


  
**[Voir les liens vers les autres documentations](#Liens-vers-les-autres-documentations)**

# Conception des parachutes

Maintenant que nos recherches pour le moteur de la fusée sont complétées, passons à la tête de la fusée.

Cette section contiendra une composante clé de notre fusée :

- Les parachutes    

Dans ce document, nous allons déterminer les dimensions des parachutes. Nous utiliserons deux parachutes pour des raisons de redondance et de sécurité. Si l'un des parachutes ne se déploie pas correctement, le deuxième devrait être fonctionnel. La descente risque d'être plus rapide que prévu, mais cela impliquera moins de risques de dommages physiques à la fusée.

### Exemple de matériel utilisé

---

Commençons par définir les paramètres essentiels à la conception des parachutes de notre fusée.

 
## Choix des paramètres des parachutes

Il est essentiel de définir les performances attendues, l’énergie disponible et la poussée potentielle du réservoir.

### Section tête : les parachutes

- Poids à vide de la fusée

- Vitesse de descente désirée

- Diamètre des parachutes

- Diamètre de l'évent (partie supérieure)

- Profondeur de la coupole (hauteur de l'arc)

- Calculs pour obtenir les dimensions en fonction des performances désirées

# 1- Calculs mathématiques pour déterminer les dimensions des parachutes

### Introduction

Pour déterminer les dimensions des parachutes, nous devons résoudre plusieurs inconnues en utilisant les relations entre les différentes variables. Nous nous basons sur la force de traînée générée par le parachute, la force gravitationnelle et les propriétés géométriques de la coupole classique.

### Variables à déterminer

  
- \( D_1 \) : Diamètre d'un parachute (en mètres)

- \( D_2 \) : Diamètre de l'évent (en mètres)

- \( V \) : Vitesse de chute (5 m/s à titre d'exemple pour les calculs)

- \( m \) : Poids à vide de la fusée (3.175 kg / 7 lb, à titre d'exemple pour les calculs)

- \( h \) : Profondeur de la coupole (en mètres)

- \( A \) : Surface du parachute, avec \( A = \pi R^2 \) (en m²), où \( R \) est le rayon du parachute

  

### Variables connues

  

- \( C_d \) : Coefficient de traînée (typiquement 1.5 pour une coupole classique)

- \( \rho \) : Densité de l'air (≈ 1.225 kg/m³ au niveau de la mer)

- \( g = 9.81 \, \text{m/s}^2 \) : Constante gravitationnelle

  

### Propriétés géométriques de la coupole classique

Une coupole classique est un parachute en forme de dôme hémisphérique, composée de plusieurs panneaux assemblés par couture. Elle peut être équipée d’un évent au sommet pour améliorer la stabilité et réduire l’oscillation. La profondeur (\( h \)) de la coupole correspond à un pourcentage du rayon (\( R \)), et une approximation courante est :

\[

h \approx 0.5 \times R

\]

  
### Étapes pour déterminer les dimensions


1. **Calcul de la force gravitationnelle**


   La force gravitationnelle sur l'objet est donnée par :

   \[

   F_g = m \cdot g

   \]

   Si nous avons un poids de 3.175 kg:

   \[

F_g = 3.175 \, \text{kg} \times 9.81 \, \text{m/s}^2

\]

  

\[

F_g = 31.15 \, \text{N}

\]

  

2. **Calcul de la force de traînée**

  

   La force de traînée (\( F_d \)) générée par le parachute est donnée par :

  

   \[

   F_d = \frac{1}{2} C_d \rho A V^2

   \]

  

   Où \( A = \pi R^2 \) est la surface du parachute et \( V \) est la vitesse de chute.

   Si nous désirons une vitesse de chute de 5 m/s

  

   La force de traînée (\( F_d \)) est donnée par :

  

\[

F_d = 0.5 \times 1.5 \times 1.225 \times \pi R^2 \times 25

\]

  

\[

F_d = 22.953 \times \pi R^2

\]

  

3. **Équilibre des forces (régime stationnaire)**

  

   En régime stationnaire, la force de traînée (\( F_d \)) doit être égale à la force gravitationnelle (\( F_g \)) :

  

   \[

   F_d = F_g

   \]

  

   Ce qui donne :

  

   \[

   \frac{1}{2} C_d \rho \pi R^2 V^2 = m \cdot g

   \]

  

   À partir de cette équation, tu peux résoudre pour \( R \), le rayon du parachute.

  

4. **Calcul du rayon \( R \)**

  

    Isolons \( R^2 \) dans l'équation :

  

    \[

    R^2 = \frac{31.15}{22.953 \times \pi}

    \]

  

    \[

    R^2 = \frac{31.15}{72.141}

    \]

  

    \[

    R^2 \approx 0.431 \, \text{m}^2

    \]

  

    Donc,

  

    \[

    R = \sqrt{0.431} \approx 0.656 \, \text{m}

    \]

  
  

5. **Calcul du diamètre du parachute**

  

   Une fois que tu as calculé le rayon \( R \), tu peux déterminer le diamètre \( D_1 \) du parachute en utilisant :

  

   \[

   D_1 = 2 \times R

   \]

    Donc,

  

    \[

    2 \times 0.656\, \text{m} = 1.312\, \text{m}

    \]

  

6. **Calcul de la profondeur de la coupole**

  

   La profondeur de la coupole (\( h \)) est généralement un pourcentage du rayon \( R \), donc :

  

   \[

   h \approx 0.5 \times R

   \]

  

    Donc,

  

    \[

    0.5 \times 0.656\, \text{m} = 0.328\, \text{m}

    \]

  

7. **Calcul du diamètre de l'évent**

  

   Le diamètre de l'évent (\( D_2 \)) peut être estimé en fonction de la taille du parachute et des conditions de déploiement. En général, il varie entre 10% et 20% du diamètre total du parachute.

  

   \[

   D_2 = 0.1 \times D_1 \quad

   \]

  

   Donc,

  

    \[

   0.1 \times 1.312\, \text{m} = 0.1312\, \text{m}

   \]

  

#### Nous avons un parachute ! Séparons les propriétés pour en utiliser 2

Les calculs précédents ont permis de déterminer les dimensions nécessaires pour un parachute en forme de coupole classique, pour un poids à vide de la fusée de 3,175 kg et une vitesse de descente de 5 m/s (valeurs données à titre d’exemple). Nous avons précédemment évoqué l’utilisation de deux parachutes pour des raisons de redondance et de sécurité. Deux options s’offrent à vous :

- Utiliser 2 parachutes avec les mêmes dimensions calculées précédemment.

- Répartir les mêmes valeurs (poids et vitesse) sur 2 parachutes.

1. **Implication de la première option :**

  
Le fait de doubler le nombre de parachutes ne réduit pas la vitesse de descente de moitié, mais selon un autre facteur. La vitesse de descente (ou vitesse terminale) dépend de l’équilibre entre la force gravitationnelle ( \( F_g \) ) et la force de traînée ( \( F_d \) ):

    \[

    F_d = F_g

    \]

    La force de traînée est proportionnelle à la surface du parachute :

  

    \[

    F_d \propto A

    \]

  
La vitesse terminale est inversement proportionnelle à la racine carrée de la surface de traînée. Ainsi, si l’on double la surface des parachutes, on réduit la vitesse de descente d’un facteur \( \frac{1}{\sqrt{2}} \),  soit environ 1.414, et non par 2. 

2. **Implication de la deuxième option :**

   Si nous souhaitons conserver les paramètres prédéterminés, nous pouvons appliquer un calcul simple pour répartir la charge sur deux parachutes plus petits.

  À partir du diamètre initial du parachute \( D_1 = 1.312 \, \text{m} \) (calculé précédemment), pour répartir la charge sur deux parachutes tout en conservant la vitesse terminale, il suffit de diviser ce diamètre par \( \frac{1}{\sqrt{2}} \)​.


    L'équation devient donc :

  

    \[

    D_2 = D_1 \times  \frac{1}{\sqrt{2}}

    \]

  

    Soit,

  

    \[

    \frac{1.312 \, \text{m}}{1.414} = 0.926 \, \text{m}

    \]

  

    Le diamètre des 2 parachutes \( D_2 \) sera donc d'environ \( 0.926 \, \text{m} \).

---

### Conclusion mathématique

En utilisant ces équations et ces étapes, tu peux déterminer les dimensions nécessaires pour les parachutes de ta fusée. Une fois que le rayon \( R \) est calculé, tu peux aisément obtenir le diamètre du parachute, la profondeur de la coupole et la taille de l’évent pour la stabilisation.

# 2- Géométrie des parachutes et de leurs sections

Pour dessiner les sections du parachute à assembler, nous allons utiliser des principes de géométrie. Pour élaborer un plan, nous utiliserons un site internet facile d’utilisation, gratuit et open source.


https://www.geogebra.org/

  

Une fois un profile créé sur se site, ses fonctionnalités vous seront disponible.

  

### Création de la forme du parachute.

  

Ouvrez un nouveau projet, et suivez les instruction suivantes:

  

Avec les dimensions calculées précédament placez les points sur la grille.

  

- 2 points pour le diamètre du parachute.

- 2 points pour la profondeur du parachute pour la dimention hauteur de la coupole.

- Créez un cercle qui passe par 3 points.

- Utilisez l'outil de compas pour placer le centre du cercle.

- Utiliser l'outil d'arc de sercle pour isoler la longueur de l'arc créé.

  

![Définition_Longeur_arc](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/Geo_Para_ARC_isole.png&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

![Définition_Longeur_arc](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/Geo_Para_ARC_isole2.png&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

Vopus venez d'isoler la valeur de l'arc "E" qui représentera la hauteur d'une section du parachute.

  

### Création d'une section du Parachute

  

Commencez par déterminer le nombre de sections que vous voulez utiliser pour assembler le parachute.

  
  

\(n\) = Nombre de sections désirées

\(D\) = Diamètre du parachute calculé

\(b\) = longueur de la base d'une section

  

Avec l'équation suivante:

  

\[

b = \frac{D \times \pi}{n}

\]

  

Avec le nombre de sections désiré et la mesure de \(b\) créez un nouveau projet pour placer les points connu

  

![Définition_section_parachute](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/Section.png&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

Avec les mêmes outils que l'exercice précédent, déterminez un arc pour les côtés de chaque section. A noter, cette opération vous permet de créer un arc à votre gout.

  

Avec un point centre déterminé pour tracer les arcs (A-D et B-D) reproduire le dessin sur une feuille de papier au nombre de sections désirées. Il vous est conseillé de faire un prototype papier à une échelle réduite pour tester la forme désiré de votre parachute.

  

### Assemblage, couture du parachute

  

Une fois votre forme de section déterminés, il vous est recommandé de vous référer à votre mère, grand mère, ou ami qui a de l'expérience en couture.

  

#### Voici quelques photos pour vous guider

  

- Tracer le patron des sections selon vos mesures déterminées:

![Tracage_patron](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/Trace_Patron.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

- Découper le tissus grâce au patron. Un premier essait dans un vieux tissu comme un drap vous permettera de vérifier l'assemblage:

![DecoupTest](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/DecoupeTest.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

- Procédez à un assemblage simple des sections pour le parachute d'essai:

![AssTest](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/AssTest.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

- Parfois des erreurs se glissent! Comme ici les côtés sont droit et non courbe pour créer une coupole. Corrigez et procédez au découpage des sections officiel du parachute:

![DecoupeOfficiel](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/DecoupeOfficiel.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

![DecoupeOfficiel](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/DecoupeOfficiel2.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

- À l'aide de machine à coudre, Assemblez les sections. L'utilisation d'une surjeteuse permettra un assemblage solide:

![Machines](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/Machines.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

- Un petit repassage n'est jamais de trop et permettra de plier les joints pour les passes de couture qui solidifiront les passes de surgeteuses:

![Repasser](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/RepasserCoutures.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

- Une fois votre parachute assemblé, Ajoutez des Œillets pour passer les ficelles qui attacheront le parachute à la fusée (sustentes). Un minimum d'une douzaines est recommandé. La longueur des sustentes devrait se situer entre le diamètre du parachute une fois et demis le diamètre. Des tests vous aiderons à déterminer la bonne longueur:

![Oeuillets](https://dev.azure.com/csf-dfc/97ac6474-55fb-4685-b2f7-681d83eee47a/_apis/git/repositories/64d4f1d1-0a61-44dd-9752-ca3b58b34cd5/items?path=/ImagesParachutes/Oeuillets.jpg&versionDescriptor%5BversionOptions%5D=0&versionDescriptor%5BversionType%5D=0&versionDescriptor%5Bversion%5D=main&resolveLfs=true&%24format=octetStream&api-version=5.0)

  

*Ajouter images des parachutes terminée et de l'assemblage des sustentes dans les œillets*

  
  

# Conclusion

  

Encore une fois, grâce aux mathématiques et à la géométrie, nous avons défini les paramètres pour la fabrication du parachute. Cette étape très importante nous permettra de lancer et de réutiliser notre fusée plusieurs fois et ainsi d’accumuler des données, de les comparer, et même d’essayer de prédire des valeurs avec des paramètres différents. N’oubliez pas que les dimensions utilisées dans les équations et les dessins sont à titre d’exemple et que vous devrez définir les variables selon vos besoins et les paramètres établis.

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