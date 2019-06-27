Profiling is accessible from `Window > Profiler`.

## Classic Games
### Space Shooter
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

### CubeSlide
A 3D Game with on average 10 Cube GameObject with simple textures.  

![alt text](img/games/CubeSlide.png "CubeSlide")

The average CPU usage is 17ms  
The SceneLoad is near 66ms (first peak)  
The fire particles animation is near 60ms (second peak)  

![alt text](img/profile/CubeSlide.png "CubeSlide Profile")

### Sci-Fi
A 3D FPS Game with hundreds of GameObjects, animated or not, complex textures and lights effects.  

![alt text](img/games/Sci_Fi.png "Sci-Fi Game")

The profiler shows an average CPU usage of 8ms and peaks close to 66ms slowing down the game to 15FPS.

![alt text](img/profile/Sci_Fi_PP_on.png "Sci-Fi Post Processing On")

When turning off the Post Processing Volumes, the average is the same but peaks remain below 20ms.  
Game's fluidity is much better.

![alt text](img/profile/Sci_Fi_PP_off.png "Sci-Fi Post Processing Off")

## Vuforia Applications
### Royan
An ImageTarget Vuforia Application, detecting an image of Royan's beach and displaying a simple 3D Cube on it.

![alt text](img/games/Royan.png "Royan")

The same applications but displaying a Virtual Button which is trigger when covered.

### Gorilla
An ImageTarget Vuforia Application, populated with LowPoly assets and an animated Gorilla.  

![alt text](img/games/Gorilla.png "Gorilla")

### Esthederm
A Multi-ImagesTarget Vuforia Application, detecting multiple surfaces of a Cuboid.  

![alt text](img/games/Esthederm.png "Esthederm")