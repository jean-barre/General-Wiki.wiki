## VR developer guidelines
Unity3D and Unreal are the two main engines for VR games develoment.  
Unreal manage to produce a game with a few lines of code while Unity enables
more customization but require more coding skills in C#:
**It does mean you have better creative control over your applications.**  

    1. Mobile VR is a good place to start. Documentation shows how to set up the
    dedicated SDK (Google Cardboard, Samsung Gear VR) on the engine.
    2. Learn traditional game development: game design, physics, animation, 3D.

Keep in mind the user learns by mimetism. He must be told to move once he wear a VR headset.

Two technologies enable to make a physical object a Unity GameObject:
- for an industrial object, use 3D modeling tools such as ProBuilder
- for others, use photogrammetry and RealityCapture. See [Unity workflow](https://unity3d.com/files/solutions/photogrammetry/Unity-Photogrammetry-Workflow_2017-07_v2.pdf). Obscura is also a good iPhone app for capture.

NVIDIA promotes its own SDK called NVIDIA Works, featuring graphics breakthrough such as Foveated. But it is said not to be mature enough according to the Unity community.

In order to evoid motion sickness, it is common to maintain the CPU and GPU above 11ms / 90FPS.

## VR Development

In the past Unity plugins for VR development used to be platform dependant. Steam developed a plugin supported by its own VR headset.  
Then VRTK came up, a free plugin managing the SteamVR one, the Oculus one, the VR simulator and others. It brought cross-platform development for the corresponding target headsets.  
Recently Unity developed the XR Plugin Manager and the XR Interaction Toolkit which altogether provide more or less the same features.

## Headset: how it works

Mode de fonctionnement du HTC Vive (et probablement la majeur partie des headsets VR):
1. Le casque calcule sa position en communiquant par infrarouge avec les Lighthouses au travers de ses alvéoles.
2. Les contrôleurs calculent de manière similaire leur position et la communiquent au casque.
3. Le casque transmet au PC (via USB) ces trois positions et orientations
4. Le PC (via le moteur Unity) calcule l'image de l'environnement virtuel associé à ces positions.
5. Le PC transmet au casque (via HDMI) l'image et le son calculés.

Le leap motion permet le suivi des mains sans gants et la reconnaissance de figures de doigts.

## Projects Financing

Emissive Scan Pyramid VR Project was financed by Dassault.  
Emissive Louvre Mona Lisa Project was financed by Vive Art.

## Headset benchmark

Please visit [this](https://thinkmobiles.com/blog/best-vr-hardware/) source.

**Oculus** partnered with Lenovo  
PC based model: Oculus Rift S (450$)  
Standalone model: Oculus Go  (200$), Oculus Quest (500$)

**HTC**  
The HTC Vive Pro is the most advanced headset but also the most expansive
(800$).  
It embeds the latest VR features.  
A 200$ accessory will make it wireless in the coming future.  

**PSVR** is the most accessible device (249$). The PS4 based headset makes it the
most sold one.  

**Windows**  
The company is partneering with Samsung, Lenovo and Acer to develop a mixed
reality headset.  
Samsung Odyssey (300$).  
Acer MR headset.  
HP Reverb (600$).  

**Smartphone VR headsets**
- Samsung Gear (130$)
- Google Daydream View (100$)
- Google cardboard (15$)
- Merge VR Goggles (30$)

Oculus Rift vs HTC Vive:
- game store: larger
- controllers: more ergonomic, ready for gaming, made for small hands
- tracking: less accurate 
- graphics: a bit less performant