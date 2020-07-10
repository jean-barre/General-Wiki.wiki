### Training plan
Since the Unity3D development environment applied to eXtended Reality is a very large topic, I decided to be organized in the way to tackle it. In order to do so, I followed this training plan:

1. I built my first game using the 10 first videos of [this](https://www.youtube.com/watch?v=j48LtUkZRjU&list=PLPV2KyIb3jR5QFsefuO2RlAgWEz6EvVi6) YouTube tutorial.

2. I followed a Udemy Online [course](https://www.udemy.com/the-ultimate-guide-to-game-development-with-unity/) about 2D and 3D game design. The Unity Technology official instructor delivered me a certification.

3. I experienced the [Vuforia](Vuforia-experimentation) SDK.

4. I did a two weeks training with the Tech'NSmile company based in Toulouse.  
The first week was dedicated to SteamVR and VRTK SDKs.  
The second week, we trained over the ARCore and ARKit SDKs.

### Collaboration
A user friendly **Collaborate** option of Unity provides versioning through the editor cloud. It is preferred to Git for many users since it is simpler to use than Git itself. Will it remain free for long?  
A plugin called [**Github for Unity**](https://assetstore.unity.com/packages/tools/version-control/github-for-unity-118069) integrates a user interface for Git versioning in the editor. If configured, it also manages large file storage (Git LFS 2.0).

For project versioning of a Unity project, only track the content of the Assets and Project Settings folders, the rest of it can be set in the gitignore.

### General  
- Make use of layers, mainly as background and foreground
- User input Degree Of Freedom is accessible through `Edit > Project Settings > Input`. 
- A coroutine is made for delayed actions. Its return type is `IEnumerator`. If a coroutine is called from a destroyed object, it won't yield.
- A GameManager is useful for managing the global state machine
- `PlayerPrefs` is a good way to store information between game session
- Export to Mobile using the Standard Assets package which features Cross Platform Input
- Disabling renderers might help to have good performance on Mobile platforms
- A handle can be set using a SerializeField, or using the `GameObject.Find(string)` method or using the `GameObject.FindWithTag(string)` method.

It is usual to make use of the **PostProcessing v2** package. From Unity 2018.2+ it can be imported through `Window > Package Manager`. Otherwise it can be cloned from (Github)[https://github.com/Unity-Technologies/PostProcessing].  
- Add a specific "Post Processing" layer to the Game
- Add the `Post Processing Layer` component to the main camera. Set its layer to the freshly created
- Create an empty GameObject, set its layer to the right one and add a `Post Processing Volume` component to it  
The profile design may require to turn the Color Player settings from Gamma to Linear. Be aware this might increase the application CPU usage.  

> Afin de publier un package sur l'Asset Store d'Unity, je dois vérifier que je suis à l'origine de la  
> totalité du code et je suis prêt à rendre tout accessible (royalty free).  
> on ne peut protéger quelqu'un qui a acheté un package de le partager.  

### Populating the scene
In order to populate a scene with models and behaviors, here are the main steps:
- Drag a Sprite from the imported assets to the project hierarchy
- Scale it
- Give it an associated script and fill the initialization (`private void Start()`) method
- Optionally: assign it a Collider
- Optionally: assign it a RigidBody
- Store it as a prefab
- Enable and disable it accordingly to the story/game
- React to user input
- Animate objects on creation, movement and/or destruction

In order to make communications between different GameObjects, it is necessary to have a reference.
This reference can be a `public property`/`[SerializeField]` set in the Inspector or it can be a property initialized using the `GetComponent<>` generic function. According to the community, there is not much difference between the two except that the first one is better for performance, the second one is more robust (see if you edit the property name).

### Conventions
- Store every scene in a directory called **_Scenes** in the Assets
- Store every prefab in a directory called **Prefabs** in the Assets. A prefab is useful in order to create several instances of the same GameObject. Hitting the `Apply` button of an instance would affect the prefab parameters.
- Name any private variable starting with an underscore

### 2D Games
- The background is a Shader applied to a specifically created Material. This material is then set as component to a 3D Asset Quad. A background overlay can be set using a Sprite as Quad's child.
- Best practice is to use different layers (background and foreground)
- The player is a Sprite dragged in the project. A C# script is assigned to it in order to set the initial position of this player
- Collision between two objects is detected by setting a 2D Collider (Box or Circle) to both object, a RigidBody to one of them and to check the 'isTrigger' box

### 3D Games
- A CharacterController is dedicated to first or third person games since it provides a `Move(Vector3)` method
- Constraint character move to the surface using the Bake option of the Navigation Window for the ground. Then set a **Nav Mesh Agent** to the character
- Collision is also detected using Collider. A `OnTriggerStay(Collider)` method also exists to be called at every frame as long as the collision remains.
- Prevent visual collisions by adding layers. Then set a new Camera with the **Depth only** clear flag and a Culling mask on the new layer. All child object are set to the new layer.

### UI
- Any UI element is placed in a Canvas. It is useful this Canvas holds a `UIManager`script
- Use Anchors to make good positioning

### Audio Content
- Assign an `AudioSource` component to the GameObject responsible for the audio trigger
- Get a reference using the `GetComponent<AudioSource>()` method
- Call the `Play()` method on the reference when needed
NB: the `AudioSource.PlayClipAtPoint(AudioClip, Camera.main.transform.position, 1f)` can be useful if the GameObject has to be destroyed.

### Lighting
It is controlled by Light specific game objects such as **Directional Light**, **Point Light** or **Reflection Probe** and by parameters of Shaders: Metallic, Smoothness and Normal Map.

**Baking** (calque qui superpose les informations de lumière sur les informations de couleur) gère la densité de l'environnement, l'origine de la lumière est fixé.  
`Window > Rendering > Lighting Settings`  
- La lumière "Baked" / statique met en lumière les GameObject statiques.  
- La lumière "Realtime" / dynamique met en lumière les GameObject dynamiques.  
`GameObject > Light > LightProbeGroup` = modélisé dans Unity par une cage. Probe = "sonde".  
Les éléments dynamiques dans la cage reçoivent la lumière statique.  
--> Quand l'environnement est connu il est préférable de définir des lumières / objets statiques.  

La réflexion de la Skybox apparaît en jouant sur l'aspect métallique du Matériel.  
Le **ReflectionProbe** permet de créer de la réflexion entre divers objets.  

L'**ambiant occlusion** donne l'effet sombre définit sur le contour d'un objet.  

### Animations
In order to give a GameObject a dynamic animation system, it is necessary to play with the Animator.
- Create as many animation clips (in the Animation Window) as there are states for the GameObject (ex: idle, turn left, turn right)
- Create transition between those states in the Animator Window
- Create parameters and conditions for those transitions to be triggered
- Create a dedicated script and assign it to the GameObject
- Set a handle to the Animator and use methods such as `SetBool(string name, bool value)` to edit transitions parameter

> Unity travaille avec des Quaternions au lieu des angles d'Euler pour les rotations afin d'éviter l'effet > de Gimbal Lock (blocage de cadran).

### Post Processing
It is usual to set the **Color Space** to Linear: `Edit > Project Settings > Player > Color Space`. Another great trick is using Post Processing Profile:
- Import the Post Processing stack from the Asset Store
- Create a Post Processing Profile in your project
- Add a Post Processing Behavior script component to the main camera
- Set the Post Processing Profile as the parameter of this component
Then work on the Post Processing Profile:
- Keep the Fog checked
- Enable Antialiasing
- Enable Ambiant Occlusion: it helps to feel perspective
- Enable Depth of field to focus on specific regions of the vision field
- Enable Motion blur to blur the view when the camera moves
- Enable Bloom to play with light intensity. Nevertheless, it may flick a bit: Check the Anti Flicker option
- Enable Color Grading to make the Images blend all together: 
    - Turn the Tonemapper to Filmic in order to make a cinematic feeling
    - Play with color curves
    - Turn intensity of Chromatic aberration to one to make a Fisheye effect
- Enable the Vignette effect to focus on the center of the scene

### Co-Op Mode
Setup:
- Rename your scene to Single Player
- Duplicate it to the Co-Op one
- Open the Co-Op scene
- Drag two players to the scene, set a color for each one
- Draw a Main Menu in a New Scene:
    - Unity Samples UI (from the Asset Store) might be helpful
    - Set a Single Player and a Co-Op Mode Buttons
    - Create a MainMenu C# script loading the right scene when those buttons are clicked
- Move out from the Player script any general action
- Next is coming soon...

### Saving Data
Any asset is store using a binary or text format (according to the project settings). This is a serialized representation of this asset. In case of text format, the YAML is used.  
This serialization enables Unity to make any object visible in the inspector.  
Thus any custom C# class or struct can be visible in the inspector if marked as `[Serializable]`.  

It is common to use a GameController singleton (DontDestroyOnLoad) to share data between scenes.  

A scriptable data object is useful to have a specific asset containing the data. (ex: AR Core image database).  

There are two methods for saving serializable objects locally on the running machine. Either using PlayerPrefs or using FileStreams.  
The JsonUtility and BinaryFormatter are popular for data formatting.

### Game Profiling
Profiling is accessible from `Window > Profiler`.

#### Space Shooter
A 2D Game with a Post Processing Volume and on average 4 2D Animated GameObjects in the Scene made of 512x512 pictures.  

![alt text](img/games/Space_Shooter.png "Space Shooter")

The average CPU usage is 6ms.  
Regular peaks climb up the CPU usage to 8ms. The chart legend shows those peaks are due to V Sync count.  
According to the Unity documentation, this Quality Option is described as:  
>Choose to synchronize rendering with vertical blanks or not to synchronize at all. Unity can synchronize rendering with the refresh rate of the display device to avoid tearing artifacts.

![alt text](img/profile/Space_Shooter_Vsync_on.png "Space Shooter Vsync On")

I profiled the same game disabling the V Sync count Quality option. The result is an average of 4ms CPU usage:

![alt text](img/profile/Space_Shooter_Vsync_off.png "Space Shooter Vsync Off")

I profiled the same game disabling the Post Processing Volume, the CPU usage is unchanged.  
I profiled the same game in its Mobile version on my Android Xiaomi MI 9 SE. The average CPU usage is 31ms.

![alt text](img/profile/Space_Shooter_mobile.png "Space Shooter Mobile")

#### CubeSlide
A 3D Game with on average 10 Cube GameObject with simple textures.  

![alt text](img/games/CubeSlide.png "CubeSlide")

The average CPU usage is 17ms  
The SceneLoad is near 66ms (first peak)  
The fire particles animation is near 60ms (second peak)  

![alt text](img/profile/CubeSlide.png "CubeSlide Profile")

#### Sci-Fi
A 3D FPS Game with hundreds of GameObjects, animated or not, complex textures and lights effects.  

![alt text](img/games/Sci_Fi.png "Sci-Fi Game")

The profiler shows an average CPU usage of 8ms and peaks close to 66ms slowing down the game to 15FPS.

![alt text](img/profile/Sci_Fi_PP_on.png "Sci-Fi Post Processing On")

When turning off the Post Processing Volumes, the average is the same but peaks remain below 20ms.  
Game's fluidity is much better.

![alt text](img/profile/Sci_Fi_PP_off.png "Sci-Fi Post Processing Off")

### Unity / AR / VR Development Material
Configuration minimale / optimale pour le développement:  
- Carte graphique: NVIDIA 1070M
- Processeur: i7
- Mémoire vive: 16Go (voire 32Go) de RAM
- Mémoire: Disque dur SSD (voire M2)

Les modèles de la marque **DELL** offrent une grande stabilité et durabilité grâce à leurs composants qui ont en général 6 mois d'age à l'achat.  
**Alienware** dispose de la même politique sur les composants.   
Il est donc recommandé d'opter pour un Alienware conçu par DELL.  
De l'autre côté la marque allemande **XMG** semble offrir des machines portables de grande qualité : machines à boitier clevo, carte mère de desktop dans un PC portable --> processeur non bridé.

### Licensing and community
A partir de 400K€ de CA, la licence Unity vaut 125$/poste.  
Les Unite sont des conférences intéressantes pour réaliser des contacts accessible en [redifférées](https://unite.unity.com/archive/2016).  
Les Game Jam permettent de donner de la visibilité et d'expérimenter le design de jeu vidéos.  

Documentation:
- Livres Programmation / Tête la première
- Game Programming Patterns.
- Unity 5 Game Optimization.
- Unity 5.x Shaders and Effects Cookbook (les techniques de réalisation de Shaders évoluent beaucoup).
- Abonnement Packt Pub constituent une très bonne édition.

Outils externes à Unity:
- Outils de modélisation: 3DStudioMax, Maya, Blender, ProBuilder / ProGrid pour du proto  
- Outils audio: Pro Tools, Audacity, Reaper   
- Outils de texture: Substance Painter / Designer  
- Chaines YouTube de tutoriel : Unity3D > playlist Tutorials et Brackeys
- Twitter: #unitytips #tips4unity @andytouch 

The following Asset Store packages can be useful:
- Unity Essentials / Asset Packs
- Unity Technologies
- SVG Importer
- PlayMaker: créer des évènements sans taper de code
- Text Mesh Pro
- P.A.T.C.H: compilation dynamique
- AAA - Tesselation
- iTween, DOTwins, GOTween, LeanTween: courbe entre des points