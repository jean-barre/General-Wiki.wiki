# AR / VR Learning

L'utilisateur apprend par mimétisme.  
Pousser l'utilisateur à se déplacer lorsqu'il met un masque VR.  

Baking (calque qui superpose les informations de lumière sur les informations de couleur) gère la densité de l'environnement, l'origine de la lumière est fixé.  
Window > Rendering > Lighting Settings  
La lumière "Baked" / statique met en lumière les GameObject statiques.  
La lumière "Realtime" / dynamique met en lumière les GameObject dynamiques.  
GameObject > Light > LightProbeGroup = modélisé dans Unity par une cage. Probe = "sonde".  
Les éléments dynamiques dans la cage reçoivent la lumière statique.  
--> Quand l'environnement est connu il est préférable de définir des lumières / objets statiques.  

Réflexion de la Skybox apparaît en jouant sur l'aspect métallique du Matériel.  
Le ReflectionProbe permet de créer de la réflexion entre divers objets.  

L'ambiance occlusion l'effet sombre qui est définit sur le contour.  

La création de modèles composés de points caractéristiques est basée sur les chaînes de Markov.  

ARKit définit une phase d'expiration sur ses applications sauf si le compte développeur est activé.  

Sketcher / dessiner des storyboard pour scénariser.  

Afin de publier un package sur l'Asset Store d'Unity, je dois vérifier que je suis à l'origine de la totalité du code et je suis prêt à rendre tout accessible (royalty free).  
on ne peut protéger quelqu'un qui a acheté un package de le partager.  

Le leap motion permet le suivi des mains sans gants et la reconnaissance de figures de doigts.

Le HW pour l'AR: meta, MagicLeap, HoloLens aux prix respectifs de 1500€, 2500€, ~3000€.

Oculus Rift vs HTC Vive:
- un catalogue plus riche
- des manettes plus ergonomiques, adaptées aux petites mains et prêtes au gaming
- un tracking moins précis
- des graphismes légèrement moins performant

Mode de fonctionnement du HTC Vive (et probablement la majeur partie des headsets VR):
1. Le casque calcule sa position en communiquant par infrarouge avec les Lighthouses au travers de ses alvéoles.
2. Les contrôleurs calculent de manière similaire leur position et la communiquent au casque.
3. Le casque transmet au PC (via USB) ces trois positions et orientations
4. Le PC (via le moteur Unity) calcule l'image de l'environnement virtuel associé à ces positions.
5. Le PC transmet au casque (via HDMI) l'image et le son calculés.

D'un objet physique en GameObject Unity:
- objet industriel: outil de conception 3D (ProBuilder)
- autre: utiliser la photogrammétrie et RealityCapture voir le [workflow Unity](https://unity3d.com/files/solutions/photogrammetry/Unity-Photogrammetry-Workflow_2017-07_v2.pdf)  
Obscura est une bonne application iPhone pour réaliser la prise d'images.  

Unity travaille avec des Quaternions au lieu des angles d'Euler pour les rotations afin d'éviter l'effet de Gimbal Lock (blocage de cadran).

Comparatifs Casques VR:  
1. 3 DoF + manettes  
    - ~200€, detecteur de présence, lentille OK, confortable OK, cible: YouTube et joueurs et events pas chers
      + Oculus Go
      + Samsung Gear
2. 6 DoF + manettes, meilleur puissance
    + HTC Vive / Oculus Rift: ~3000€ (PC + casque) grandes zones, meilleurs résolutions, latences, cible: professionnels
    + Oculus Quest: ~500€ grand catalogue cible: jeu
    + Pi MAX 5.5K

Configuration minimale / optimale pour le développement:  
les graphistes ont besoin des plus grosses machines.
1070M NVIDIA, DELL = stabilité / durabilité, les composants ont 6 mois d'age, alienware offre les derniers composants. Le meilleur: un alliage des deux. 
portables XMG : machines à boitier clevo, carte mère de desktop dans un PC portable --> processeur non bridé.
16 (voire 32) Go RAM, Disque dur SSD (voire M2), i7

WebXR avec Mozilla:  
Peu d'intérêt tant que le marché n'est pas prêt.

Principaux soucis techniques affrontés au cours de projets AR (calibrage?) et leur solutions:  
ARKit plus stable à l'usure mais globalement pas de soucis de calibration même sur ARCore (voire Samsung Galaxy A5).

Lara Croft (Go Touch VR) deux mains avec un seul controleur.

Le projet est contenu dans le dossier Assets et Project Settings, le reste peut être inclus dans un gitignore.
A partir de 400K€ de CA, la licence Unity vaut 125$/poste.
Les Unite sont des conférences intéressantes pour réaliser des contacts accessible en [redifférées](https://unite.unity.com/archive/2016)
Les Game Jam permettent de donner de la visibilité et d'expérimenter le design de jeu vidéos.
Documentation: Livres Programmation / Tête la première
Game Programming Patterns.
Unity 5 Game Optimization.
Unity 5.x Shaders and Effects Cookbook (les techniques de réalisation de Shaders évoluent beaucoup).
Abonnement Packt Pub constituent une très bonne édition.

Outils de modélisation: 3DStudioMax, Maya, Blender, ProBuilder / ProGrid pour du proto
Outils audio: Pro Tools, Audacity, Reaper
Outils de texture: Substance Painter / Designer
Chaines YouTube de tutoriel : Unity3D > playlist Tutorials et Brackeys

Asset Store:
- Unity Essentials / Asset Packs
- Unity Technologies
- SVG Importer
- PlayMaker: créer des évènements sans taper de code
- Text Mesh Pro
- P.A.T.C.H: compilation dynamique
- AAA - Tesselation
- iTween, DOTwins, GOTween, LeanTween: courbe entre des points

Veille
Twitter: #unitytips #tips4unity @andytouch 