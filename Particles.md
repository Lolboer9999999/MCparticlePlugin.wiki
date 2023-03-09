# Particles
This plugin can use all particles listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).
## How to set up your own particles
### Initial setup
First you need to create a .yml file, you can have multiple and it can be called anything, and place it in a folder called `particles` at `./plugins/Minimap/particles/yourFile.yml.`<br />
The config file uses the .yml structure more info on how to use that can be found [here](https://github.com/Animosity/CraftIRC/wiki/Complete-idiot%27s-introduction-to-yaml).<br />
At the top of your file you need to add a key called `Particles:` this will hold all the different particles you make.<br />
### Basic particles
A particle can be added by adding a new key with the **unique** name of your particle.

for example:

```YAML
Particles:
  thisIsMyCustomParticle:
```
Each particle has some extra settings you can change to get the exact particle you want. These are added beneath the name of your particle like so.
```YAML
Particles:
  thisIsMyCustomParticle:
    type: 
    amount: 
    forceRender:  
    randomOffset:
      x: 
      y: 
      z: 
```

**type: defaults to SMALL_FLAME**

This setting is used to select what minecraft particle you want to use as a base. There are a variety of options listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).
to choose a particle simply type the name of the particle in full caps after the key like this `type: SMALL_FLAME`

**amount: defaults to 1**

This is the amount of particles that will spawn, for example `amount: 10` will spawn 10 particles. This setting accepts any positive whole number and setting this to 0 will enable the use of the setting particleVelocity.

**forceRender: defaults to false**

This setting can be either true or false. Setting it to true will force particles to render further and will encourage the playersclient to render particles regardless  of their ingame settings.

**randomOffset: defaults to x=0.0, y=0.0, z=0.0**

This setting will define the range of where particles can spawn and can be visualized as a cuboid around the spawn origin where particles can randomly spawn within its borders.

![image](https://user-images.githubusercontent.com/73173825/222954887-01cec8e8-120a-49e2-80b5-4d78fe0e6f4d.png)

The length of the sides of the cuboid are defined by the x, y and z values wich can each range from 0.0 to any positive number smaller than 2147483647.

for example:
```YAML
randomOffset:
  x: 1.0
  y: 1.0
  z: 1.0
```

will randomly spawn the particles in a 1 by 1 by 1 cube.

### Special particles

#### Directional particles

For directional particles if amount is set to 0 it will spawn one particle with the value of the key extraValue applied as speed and instead of spawning the particle at a random location it will use randomOffset as a direction vector for the particle to fly to. randomOffset will also accept negative numbers when used as direction.
extraValue can be set to any positive number.

for example:
```YAML
thisIsMyCustomParticle:
  amount: 0
  randomOffset:
    x: 1.0
    y: -1.0
    z: 1.0
  particleVelocity: 10

```

will spawn a particle with velocity 10 flyinging in the direction x=1, y=-1,z=1.<br />
A list of directional particles can be found [here](https://github.com/Lolboer9999999/MCparticlePlugin/wiki/Directional-particles).

#### SPELL_MOB particles

When using the particle SPELL_MOB or SPELL_MOB_AMBIENT you can set a custom RGB color value. This is done by setting the amount to 0 and adding the key `color:`.<br />
The values of red, green and blue each range from 0 to 255 and will default to 255.<br />
for example:
```YAML
thisIsMyCustomParticle:
    type: SPELL_MOB
    amount: 0
    color:
      red: 255
      green: 255
      blue: 0
```
will spawn a yellow particle.<br />
If you use a custom color the key randomOffset will be ignored.

#### NOTE particles

When using NOTE particles it is possible to set the color to 1 of 24 predefined colors. This is done by setting the key amount to 0 and by setting the value of the key extraValue to a number between 0 and 24.<br />
for example:
```YAML
thisIsMyCustomParticle:
    type: SPELL_MOB
    amount: 0
    extraValue: 6
```
will spawn a red note.<br />
If you use a custom color the key randomOffset will be ignored.

#### REDSTONE particles

REDSTONE particles work just like regular particles but with extra settings to change the color and size. To change the color all you have to do is add the key `color:` and set it's red,green and blue values to a number ranging from 0 to 255. To change the size you need to add the key `size:` and set it to any positive value.<br />
for example:
```YAML
thisIsMyCustomParticle:
    type: REDSTONE    
    color:
      red: 255
      green: 0
      blue: 255
    size: 0.5
```
will spawn a purple REDSTONE particle half the size of a regular one.<br />
The color will default to white and the size will default to 1.0.

#### DUST_COLOR_TRANSITION particles

DUST_COLOR_TRANSITION particles work exactly the same as REDSTONE particles with the only difference being that their color changes over time. To set the color the particle needs to change to you have to add the key `colorEnd` and set it's red,green and blue values to a number ranging from 0 to 255.<br />
for example:
```YAML
thisIsMyCustomParticle:
    type: DUST_COLOR_TRANSITION
    color:
      red: 255
      green: 0
      blue: 255
    colorEnd:
      red: 0
      green: 0
      blue: 0
    size: 0.5
```

will spawn a particle similar to the one in the REDSTONE example but instead of staying purple it will fade to black.<br />
Both colors will default to white and the size will default to 1.0.

#### Material Particles

For the particles ITEM_CRACK, BLOCK_CRACK, BLOCK_DUST,BLOCK_MARKER and FALLING_DUST it is possible to change the texture based on the selected block material. You can select a material by adding the key `material:` and setting it to on of the materials found in [this list](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). **CAUTION** for all particles but ITEM_CRACK you can only use materials that are placeable blocks.<br />
for example
```YAML
thisIsMyCustomParticle:
    type: ITEM_CRACK
    material: STONE
```
will spawn a particle colored with parts of the texture of stone.<br />
The key material will default to DIRT.

#### VIBRATION particles

The VIBRATION particle is a particle that will move from one location to another. This can be controlled by adding the key `destination` and setting its x, y and z value. The particle will then move from its origin to the destination relative to the origin. The time the particle takes to go from A to B is defined by the key `arrivalTime:`. This key can be set to any positive whole number and the particle will then take that amount of ticks to reach its destination.<br />
for example:
```YAML
thisIsMyCustomParticle:
    type: VIBRATION
    arrivalTime: 100
    destination:
      x: 0
      y: 10
      z: 0
```
will take 100 ticks aka 5sec to move 10 blocks along its y axis


