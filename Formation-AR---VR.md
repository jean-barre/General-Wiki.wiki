# AR / VR Learning

L'utilisateur apprend par mimétisme.  
Pousser l'utilisateur à se déplacer lorsqu'il met un masque VR.  

La création de modèles composés de points caractéristiques est basée sur les chaînes de Markov.  

ARKit définit une phase d'expiration sur ses applications sauf si le compte développeur est activé.  

Sketcher / dessiner des storyboard pour scénariser.  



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


Comparatifs Casques VR:  
1. 3 DoF + manettes  
    - ~200€, detecteur de présence, lentille OK, confortable OK, cible: YouTube et joueurs et events pas chers
      + Oculus Go
      + Samsung Gear
2. 6 DoF + manettes, meilleur puissance
    + HTC Vive / Oculus Rift: ~3000€ (PC + casque) grandes zones, meilleurs résolutions, latences, cible: professionnels
    + Oculus Quest: ~500€ grand catalogue cible: jeu
    + Pi MAX 5.5K


WebXR avec Mozilla:  
Peu d'intérêt tant que le marché n'est pas prêt.

Principaux soucis techniques affrontés au cours de projets AR (calibrage?) et leur solutions:  
ARKit plus stable à l'usure mais globalement pas de soucis de calibration même sur ARCore (voire Samsung Galaxy A5).

Lara Croft (Go Touch VR) deux mains avec un seul controleur.

