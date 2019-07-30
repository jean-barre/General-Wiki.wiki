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

La création de modèles composés de points caractéristiques est basée sur les chaînes de Markov.  

ARKit définit une phase d'expiration sur ses applications sauf si le compte développeur est activé.  

Sketcher / dessiner des storyboard pour scénariser.  
