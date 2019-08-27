## General

In AR development, it is recommended to draw and sketch a scenario.
ARKit looks more stable than ARCore toward calibration purpose but not big issue seems to be met with both SDKs.
A good experience is when:
- the graphic and audio quality are set at the right place
- the environment calibration is done in a transparent way
- it imposes a rythm with a growing intensity: cold open - introduction - escalation - climax

## AR Headsets and its prices

- meta supports 1M triangles / scene: 1500€
- MagicLeap supports [200 - 400]K triangles / scene: 2500€
- HoloLens supports 100K triangles / scene: ~3000€.

## SDKs State of Art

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

### 1. Vuforia
Please visit the [dedicated](Vuforia-experimentation) page.

### 2. ARCore

*HelloAR*: detect any horizontal and vertical plane. Display a 3D Andy when a hit
is detected.

*AugmentedFaces*: place the animal ears and nose at the right place.

*AugmentedImages*: could not be tested because the image database could not be
created on MacOS X 10.9.

### 3. AR Foundation

Could not be tested because Unity 2018.1+ could not be opened on MacOS X 10.9.
No big interest into this SDK since it is the features bottleneck between ARCore and ARKit.

### 4. WebARonARCore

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

This SDK is said to be the future since it requires no application installation. Nevertheless it is a bit too early since the market is not ready yet, from both popularity of the techno and material sides.