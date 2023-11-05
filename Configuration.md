**Welcome to TeleportEffects Wiki!**
<br>
In this section we will look over every option provided by the [config.yml file](https://github.com/Fulminazzo/TeleportEffects/blob/master/src/main/resources/config.yml)
and how to properly use them.
Before continuing, I will have to actually describe how the plugin works and **how** the various **particle effects are created**.
<br>
Do note though, that the majority of these parameters are _"stats for nerds"_, meaning that the **plugin will work** **without** the need of **configuring** or **editing** these values.
For many people, [duration](#duration-default-value-3), [teleport-effect](#teleport-effect-default-value-darkness), [particle-type-stage1](#fromparticle-type-stage1-default-value-glow),
[particle-type-stage2](#fromparticle-type-stage2-default-value-glow), [particle-type-stage3](#toparticle-type-stage1-default-value-smokenormal), [particle-type-stage4](#toparticle-type-stage2-default-value-endrod) and [teleporting-messages](#teleporting-messages)
will be **more than enough** to customize the user experience.
<br>
Now that we have that out of the way, let's begin!

## The Four Stages
Every teleport is composed of **four stages** of **particles spawning**.
Each one of them is characterized by some of the parameters of the [config.yml](#configyml)
and changing these, will change the stages themselves.
<br>
**Let's look over on how they are affected and from what.**
<br>
I tried my best to create useful visual representations, but as you can see, my Paint skills are not up to standards.
I hope you can understand at least something, but if you do not, try changing every value singularly and see how it affects the stages.

### Stage1
The **Stage1** is the first stage that appears. This stage lasts for **1/3** of the total [duration](#duration-default-value-3),
so, by **default**, **1 seconds**.
<br>
<p align="center">
  <img src="https://github.com/Fulminazzo/TeleportEffects/blob/master/images/Stage1.png" alt="Stage 1 Preview">
</p>

As you can see, many options interest this stage:
- [particle-type-stage1](#fromparticle-type-stage1-default-value-glow): the type of the particle (in this example ```GLOW```);
- [points](#frompoints-default-value-5): the number of points to spawn (in this example ```2```);
- [initial-offset](#frominitial-offset-default-value-90): the offset from which start spawning the particles (in this example ```90```);
- [rotation-angle](#fromrotation-angle-default-value-20): the speed at which the particles should rotate with each iteration (in this example ```20```).
Basically, if a particle starts from ```90°```, in its next iteration it will be at ```110°```;
- [height-increment](#fromheight-increment-default-value-0025): the distance in blocks between the particles of one iteration and the next one; 
- [initial-distance](#frominitial-distance-default-value-05): the initial distance from which start spawning particles (in this example ```0.5``` blocks);
- [final-distance](#fromfinal-distance-default-value-01): the final distance at which the particles should arrive (in this example ```0.1``` blocks).

Summing up, _X points_ will be equally **divided** along a **circle** that will be translated by [initial-offset](#frominitial-offset-default-value-90) _degrees_ starting from the position of the **player eyes** and of **radius** [initial-distance](#frominitial-distance-default-value-05).
Then, **every tick** (**duration between an iteration and another**), those particles will be **rotated** by [rotation-angle](#fromrotation-angle-default-value-20),
their **height** will be **+**[height-increment](#fromheight-increment-default-value-0025) blocks from their previous value, and they will be **closer** to the player.
After **1/3** [duration](#duration-default-value-3) **seconds**, the particles will have reached [final-distance](#fromfinal-distance-default-value-01),
they will **stop spawning** and [Stage2](#stage2) will begin.

### Stage2
**Stage2** will be the **followup** to [Stage1](#stage1), starting off right from where the **first stage finished**.
This stage lasts for **2/3** of the total [duration](#duration-default-value-3), 
so, by **default**, **2 seconds**.
<br>
<p align="center">
  <img src="https://github.com/Fulminazzo/TeleportEffects/blob/master/images/Stage2.png" alt="Stage 2 Preview">
</p>

This stage uses fewer parameters to function, but they are equally important:
- [particle-type-stage2](#fromparticle-type-stage2-default-value-glow): the type of the particle (in this example ```GLOW```);
- [points](#frompoints-default-value-5): the number of points to spawn (in this example ```2```);
- [initial-offset](#frominitial-offset-default-value-90): the offset from which start spawning the particles (in this example ```90```);
- [height-increment](#fromheight-increment-default-value-0025): the distance in blocks between the particles of one iteration and the next one;
- [distance](#fromfinal-distance-default-value-01): the distance from the player at which the particles will be spawned (in this example ```0.1``` blocks).

So, this stage takes directly from [Stage1](#stage1) the **last position of the particles** and from there it starts **spawning particles** both **above** and **below** that level, at [height-increment](#fromheight-increment-default-value-0025) blocks of distance from the previous iteration.
All the **other options** are **inherited and continued** from the **first stage**, but do note that in this case [final-distance](#fromfinal-distance-default-value-01)
will actually be the **initial and final distance** from the player.

### Stage3
While the previous two stages are **sequential**, the **third stage** happens **simultaneously** as the [Stage2](#stage2).
This means that it **starts** after **1/3** of the total [duration](#duration-default-value-3), and it has the **same duration** as the **second stage**.
However, **Stage3** spawns particles not around the player, as previously seen, but **at the teleport destination**.
<br>
<p align="center">
  <img src="https://github.com/Fulminazzo/TeleportEffects/blob/master/images/Stage3.png" alt="Stage 3 Preview">
</p>

Let's look over the options that affect the particles of this stage:
- [particle-type-stage1](#toparticle-type-stage1-default-value-smokenormal): the type of the particle (in this example ```SMOKE_NORMAL```);
- [distance-angle](#todistance-angle-default-value-15): the equivalent to [Stage1 points](#frompoints-default-value-5), this value represents the distance in degrees between one particle and another (in this example ```90```).
Of course, incrementing the angle will decrement the number of particles (for example ```90°``` corresponds to ```360° / 90° = 4``` points);
- [height-decrement](#toheight-decrement-default-value-015): the distance in blocks between the particles of one iteration and the next one;
- [initial-distance](#toinitial-distance-default-value-06): the initial distance from which start spawning particles (in this example ```0.6``` blocks);
- [final-distance](#tofinal-distance-default-value-001): the final distance at which the particles should arrive (in this example ```0.01``` blocks).

In conclusion, the **Stage3** starts **spawning** particles **2.5 blocks higher** than the **final destination** in a **circular radius**.
It will spawn ```360° / ```[distance-angle](#todistance-angle-default-value-15) **points** at a radius of [initial-distance](#toinitial-distance-default-value-06) blocks.
Then, these particles will **descent** by [height-decrement](#toheight-decrement-default-value-015) blocks **every tick** (**duration between an iteration and another**) until they reach the [final-distance](#tofinal-distance-default-value-001) **distance in blocks** from the destination location.
At that point, [Stage4](#stage4) will commence.

### Stage4
**Stage4** is the last and less important stage. It is directly linked to [Stage3](#stage3) ending, but it happens **after the teleport** happened (so **past** the [duration](#duration-default-value-3) seconds).
<br>
<p align="center">
  <img src="https://github.com/Fulminazzo/TeleportEffects/blob/master/images/Stage4.png" alt="Stage 4 Preview">
</p>

NOTE: in this example, **Stage4** parameters are exaggerated to better show their use.
- [particle-type-stage2](#toparticle-type-stage2-default-value-endrod): the type of the particle (in this example ```END_ROD```);
- [distance-angle](#todistance-angle-default-value-15): the equivalent to [Stage1 points](#frompoints-default-value-5), this value represents the distance in degrees between one particle and another (in this example ```90```).
  Of course, incrementing the angle will decrement the number of particles (for example ```90°``` corresponds to ```360° / 90° = 4``` points);
- delta-distance: the distance from one particle and another, calculated using the following formula:

```([to.initial-distance] - [to.final-distance]) / (to.stage4-duration) / 0.05```
- [initial-distance](#tofinal-distance-default-value-001): the distance from the destination point at which the particles will be spawned (in this example ```0.01``` blocks);
- [stage4-duration](#tostage4-duration-default-value-01): the duration after which the stage4 should be stopped (in this example ```1.0```).

So, **Stage4** particles will be spawned at the **player's feet** in a **circular radius**, similar to [Stage3](#stage3) particles, 
using the **same numbers of points** as the **previous stage**.
They will move in a **straight line** until [stage4-duration](#tostage4-duration-default-value-01) seconds will have passed, then they will be removed.

## config.yml
The following are all the parameters of the [config.yml file](https://github.com/Fulminazzo/TeleportEffects/blob/master/src/main/resources/config.yml)
each given a description and its default value.
If you did not already, **I encourage you** to **read above** to understand how to use these options at their best.

### duration (Default Value: 3)
How much the teleport should require in seconds. After _%duration%_ seconds have passed, if the player has not moved, they will be teleported.

### teleport-effect (Default Value: DARKNESS)
The effect that should be applied to the player during the teleportation.
You can check out the [Spigot official docs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)
for a list of available effects, but do keep in mind that not all of these will work on earlier versions.

### whitelisted-teleport-causes (Default Value: [CHORUS_FRUIT, DISMOUNT, END_GATEWAY, END_PORTAL, ENDER_PEARL, MOUNT, NETHER_PORTAL, SPECTATE, UNKNOWN])
If you are a plugin developer this is going to be easy for you, but in synthesis the plugin intercepts every teleport and temporarily blocks it (cancels it) to start its effects.
Since there are many [entities that cause a teleport](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerTeleportEvent.TeleportCause.html)
in Minecraft, this kind of behaviour created bugs and problems of all kind. 
Therefore, this option has been created.
I advise you to **not** change anything in here, unless you have previous experience with TeleportCauses and know what you are doing.

### teleporting-messages
Since version **3.0**, **TeleportEffects** offers a whole new way of sending messages to the player.
When a teleport occurs, **four types** of **messages** are now available to be sent:
[messages](#messages), [titles](#titles), [boss-bar](#boss-bar) and [action-bar](#action-bar)

#### messages
These are strictly string **messages** that are sent to the player in **chat**.
If you set the ```every-second``` option to ```true```, they will be sent **every second** during the teleport.
To disable one (or both) of them, just leave them blank ("").

#### titles
This section allows to send **titles** and/or **subtitles** to the player.
If you set the ```every-second``` option to ```true```, they will be sent **every second** during the teleport.
To disable one (or both) of them, just leave them blank ("").

#### boss-bar
When this option is enabled, during a teleport a player will receive a **BossBar** that acts as a **countdown** for the teleport.
If a player moves, they will receive another **BossBar** (specified in ```teleport-cancelled```) with the duration specified in ```teleport-cancelled.duration```.
You can customize these BossBars as you like, but do keep in mind that in **1.8**
[colors](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/class-use/BarColor.html), 
[styles](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/class-use/BarStyle.html) and 
[flags](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/class-use/BarFlag.html) will **NOT** be available.
To disable one (or both) of them, just set the title to blank ("").

#### action-bar
Sends a "progress" **ActionBar** to the player during the teleport.
Basically, the **ActionBar** acts like a **progress bar** (or **countdown** if ```reverse``` is set to ```true```) coordinated with the teleport times.
You can specify any ```length``` you want and change both the ```progress-on``` and ```progress-off``` characters,
as well as the ```progress-cancelled``` for when the player moves before the teleport.
To disable, you can just set the ```length``` to ```0``` or all the progresses as blank ("");

#### sound
In this section you can specify which **sounds** should be **played** in certain moments of the **teleport**.
Note that the sounds provided in [Bukkit Sounds](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)
are **NOT cross-compatible among versions**, therefore you will need to find the correct sound for the version you are working with!
<br>
<br>
### from.particle-type-stage1 (Default Value: GLOW)
The particle effect to be played at [Stage1](#stage1).
You can check out the [Spigot official docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)
for a list of available particles, but do keep in mind that not all of these will work on earlier versions
(if you are on **1.13 or earlier** you will need to use [this page](https://helpch.at/docs/1.8/org/bukkit/Effect.html)).

### from.particle-type-stage2 (Default Value: GLOW)
The particle effect to be played at [Stage2](#stage2).
You can check out the [Spigot official docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)
for a list of available particles, but do keep in mind that not all of these will work on earlier versions
(if you are on **1.13 or earlier** you will need to use [this page](https://helpch.at/docs/1.8/org/bukkit/Effect.html)).

### from.points (Default Value: 5)
The amount of points to spawn during [Stage1](#stage1).

### from.initial-offset (Default Value: 90)
The initial offset from which start the particles rotation and ascension expressed in degrees.
Do keep in mind that 0 means in front of the player.

### from.rotation-angle (Default Value: 20)
The speed at which the particles should rotate with each iteration expressed in degrees.

### from.height-increment (Default Value: 0.025)
The distance between the particles of one iteration and another in blocks.
A low value is advised to prevent particles from skyrocketing into air.

### from.initial-distance (Default Value: 0.5)
The distance in blocks from which the particles should start to appear.

### from.final-distance (Default Value: 0.1)
The distance in blocks at which the particles should arrive before disappearing.

### from.clear-first-stage-locations (Default Value: true)
If this option is set to ```false```, previous particles will be respawned in each iteration of [Stage1](#stage1), allowing to create cylinders or walls "of particles".

### from.clear-second-stage-locations (Default Value: true)
If this option is set to ```false```, previous particles will be respawned in each iteration of [Stage2](#stage2), allowing to create cylinders or walls "of particles".
<br>
### to.particle-type-stage1 (Default Value: SMOKE_NORMAL)
The particle effect to be played at [Stage3](#stage3).
You can check out the [Spigot official docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)
for a list of available particles, but do keep in mind that not all of these will work on earlier versions
(if you are on **1.13 or earlier** you will need to use [this page](https://helpch.at/docs/1.8/org/bukkit/Effect.html)).

### to.particle-type-stage2 (Default Value: END_ROD)
The particle effect to be played at [Stage4](#stage4).
You can check out the [Spigot official docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)
for a list of available particles, but do keep in mind that not all of these will work on earlier versions
(if you are on **1.13 or earlier** you will need to use [this page](https://helpch.at/docs/1.8/org/bukkit/Effect.html)).

### to.distance-angle (Default Value: 15)
The distance between one particle and another expressed in degrees.
Higher values mean lower particles.

### to.height-decrement (Default Value: 0.15)
The distance between the particles of one iteration and another in blocks.
A low value is advised to prevent particles from going too deep underground.

### to.initial-distance (Default Value: 0.6)
The distance in blocks from which the particles should start to appear.

### to.final-distance (Default Value: 0.01)
The distance in blocks at which the particles should arrive before disappearing.

### to.stage4-duration (Default Value: 0.1)
The duration of [Stage4](#stage4) expressed in seconds.