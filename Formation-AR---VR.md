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

Comparatifs Masques VR:
+ HTC Vive:
+ Oculus:
+ Oculus Quest:

Configuration minimale / optimale pour le développement:

Configuration minimale / optimale pour l'exécution:

Principaux soucis techniques affrontés au cours de projets AR (calibrage?) et leur solutions:

WebVR avec Mozilla: