## 0. State of Art

The following SDK were mentioned during my research:

- Wikitude SDK
- Kudan AR SDK
- Simple CV
- Vuforia AR SDK
- ARKit
- ARCore
- AR.js
- ARToolKit
- AR Foundation
- Spark AR Studio (Facebook)
- WayRay (Automotive)
- ViewAR

## 1. Vuforia
Here are the main steps for building a Vuforia App using Unity.
```
Create an ARCamera (Vuforia GameObject).
Remove the original camera.
Activate the Vuforia XR Settings in Player settings.
Import a database dowloaded from the Vuforia Developer Portal.
In the menu `Window > Vuforia Configuration` set the Vuforia App License key and activate the database.
Set a Vuforia Asset Target and its database.
Set a GameObject to appear when the "target" is detected.
```
According to the type of the input target (image, model or physical object), the Vuforia Asset Target and the database design is different.
- Image: import an image to a dataset and set it to an ImageTarget
- Model: use the *Model Target Generator* (MTG) to convert an existing 3D model into a Vuforia Engine dataset and set it to a ModelTarget.
- Object: use the *Vuforia Object Scanner* (Android App) to scan a physical object, export it as an Object Data file and set the dataset to an ObjectTarget. 
 
A version using a plane material has to be explored.

## 2. ARCore

*HelloAR*: detect any horizontal and vertical plane. Display a 3D Andy when a hit
is detected.

*AugmentedFaces*: place the animal ears and nose at the right place.

*AugmentedImages*: could not be tested because the image database could not be
created on MacOS X 10.9.

## 3. AR Foundation

Could not be tested because Unity 2018.1+ could not be opened on MacOS X 10.9.

## 4. WebARonARCore

I followed a Medium post tutorial:
```
Install the ARCore APK Developer Preview 1
Install the WebARonARCore APK: a experimental version of chromium.
Start a Web server using the A-Frame JS framework (built on top of WebGL,
Three.js and Custom Element) from Mozilla. It allows to create 3D Scenes and
Virtual Reality experiences.
```

In order to do so, I had to build WebARonARCore using my Linux machine.  
But I could not find any Android device able to support ARCore APK Developer Preview 1 yet.
