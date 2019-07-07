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
> In order to experiment this SDK features, you can import the Vuforia Sample Core from the Unity Asset Store in a new 3D project. It should automatically set the Sample Scenes in the Build Settings. Once the target printed, the experience can be run.

The first limitation found concerns the Ground Place functionality which requires a [Vuforia Fusion Supported Device](https://library.vuforia.com/articles/Solution/vuforia-fusion-supported-devices.html).  

Now is time to build our first Vuforia App. Here is the classic flow on Unity:

0. Create an empty 3D Unity project.
1. Create an ARCamera (Vuforia GameObject). It will import the Vuforia package / assets.
2. Remove the original camera and light.
3. Switch the target platform to mobile `File > Build Settings`.  
Check the `Development Build` and `Script Debugging` options if needed.
4. Go to `Project Settings > Player Settings`:
    - Set a Package Name
    - Uncheck the Android TV Compatibility option
    - Check the Vuforia Augmented Reality Supported option of the XR Settings
5. (opt) Enable the ARCore support in Vuforia Engine following this [guide](https://library.vuforia.com/content/vuforia-library/en/articles/Solution/arcore-with-vuforia.html)
6. Import a database dowloaded from the Vuforia Developer Portal
7. In the menu `Window > Vuforia Configuration`:
    - Set the Vuforia App License key
    - if needed, activate the database
    - if needed, Enable the Track Device Pose and Set Tracking Mode to POSITIONAL for Extended Tracking
8. Set a Vuforia Asset Target and its Database file.
9. Set a GameObject to appear when the "target" is detected. It must be set as a child of the Target GameObject.
10. Set the correct World Center Mode: DEVICE, FIRST TARGET, TARGET according to the project in the ARCamera settings.

According to the type of the input target (image, model or physical object), the Vuforia Asset Target and the database design is different.
- Image: import an image to a dataset and set it to an ImageTarget
- Multi-Target: import a series of images composing a box
- Model: use the *Model Target Generator* (MTG) to convert an existing 3D model into a Vuforia Engine dataset and set it to a ModelTarget
- Object: use the *Vuforia Object Scanner* (Android App) to scan a physical object, export it as an Object Data file and set the dataset to an ObjectTarget

```
App test: One Image Target with a 3D Cube on it  
APK size: 61,4MB  
CPU profil:
- Application launch (from 0 to 8 seconds): the CPU usage vary between 9 and 34%
- Application use (from 8 to 20 seconds): the CPU usage vary between 9 and 14%
```
Vuforia features Virtual Buttons, understand a GameObject placed over a Target which detects when it is covered by user's hand. In order to impliment it, repeat the above Steps 0 to 8 and follow with:

9. Select the Target and in the Behaviour Script component, unfold the Advanced options and Click to `Add Virtual Button`
10. Set a name to the Virtual Button in its Behaviour Script and increase the sensitivity to HIGH
11. Set a position and size accordingly to the [Optimization recommendations](https://library.vuforia.com/content/vuforia-library/en/articles/Solution/Optimizing-Target-Detection-and-Tracking-Stability.html)
12. Set a child GameObject to appear and act as a Button UI, the Virtual Button itself is not visible
13. Set a C# Script to the Virtual Button to detect when it is Pressed and Released:
```c#
using UnityEngine;
using Vuforia;

public class VirtualButton : MonoBehaviour, IVirtualButtonEventHandler
{

    public GameObject virtualButtonGameObject;

     // Use this for initialization
    void Start ()
    {
        virtualButtonGameObject = GameObject.Find("VirtualButton");
        virtualButtonGameObject.GetComponent<VirtualButtonBehaviour>().RegisterEventHandler(this);
    }
     
    public void OnButtonPressed(VirtualButtonBehaviour vb)
    {
        Debug.Log("Button pressed");
    }

    public void OnButtonReleased(VirtualButtonBehaviour vb)
    {
        Debug.Log("Button released");
    }
}
```
```
App test: One Image Target with a Virtual Button and a 3D Cube on it  
APK size: 61,4MB  
CPU profil:
- Application launch (from 0 to 8 seconds): the CPU usage vary between 9 and 31%
- Application use (from 8 to 20 seconds): the CPU usage vary between 9 and 16.5%
```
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
