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
```
Create an ARCamera (Vuforia GameObject)
Remove the original camera
Activate the Vuforia XR Settings in Player settings
Set an ImageTarget and its database.
Set a GameObject to appear when the ImageTarget is detected.
```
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
