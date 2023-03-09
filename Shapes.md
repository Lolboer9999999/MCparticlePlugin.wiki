# Shapes
When using this plugin you can make use of 4 basic shapes that can then be combined into intriguing and complex effects.
## Base Shapes
The four base shapes are Ellipses, polygons, spheres and toruses. Each of these have their own unique settings to define like: size, radius, etc.<br />
They also have a few common settings like the amount of particles or the rotation.
### Initial setup
To make a shape you first need to create a .yml file, you can have multiple and you can name it anything you want, and place it in a folder called `shapes` at `./plugins/Minimap/shapes/yourFile.yml`.
The config file uses the .yml structure more info on how to use that can be found [here](https://github.com/Animosity/CraftIRC/wiki/Complete-idiot%27s-introduction-to-yaml).
In your file you need to add a key called `Shapes:` this will hold all the different shapes you make.

### Global settings
These are the settings that are used by every shape. First to make a shape you need to add a key with the unique name of your shape.<br />
for example:
```YAML
Shapes:
  myUniqueShape:
```
Then the settings can be added underneath the name of your shape. The different settings are:
#### shapeType
This is one of the most important settings as this is where you chose what type of shape you want to use. Its values can be ellipse, polygon, sphere or torus (= not case sensitive).<br />
for example:
```YAML
myUniqueShape: 
  shapeType: ellipse
```
will create an ellipse.

#### Amount
This is the amount of particles that will be spawned. It can be any whole positive number bigger than 0, though it is recommended to keep this as low as possible to increase performance. To use it simply add a key called `amount:`<br />
for example
```YAML
myUniqueShape: 
  shapeType: ellipse
  amount: 20
```
will spawn 20 particles spread evenly in the shape of an ellipse.<br />
The default value of amount is 10.

#### Particles
This setting is where you select the particles you made in [this section of the guide](https://github.com/Lolboer9999999/MCparticlePlugin/wiki/Particles).
To use it you need to add the key `particles:` and add the unique name of all the particles you want to use.<br />
for example:
```YAML
myUniqueShape: 
  shapeType: ellipse
  particles:
    - myUniqueParticle1
    - myUniqueParticle2
```
will spawn 10 particles of the type myUniqueParticle1 and 10 particles of the type myUniqueParticle2.<br />
This list is not case sensitive so capital letters cannot be used to differentiate between 2 particles.

#### AngularOffset
This is the relative rotation the shape will spawn at. To use it add a key called `angularOffset:` and set its yaw, pitch, and roll values.
The unit of these values is degrees and setting it to 360 is the same as 0 as it is a full rotation. You can use both positive and negative numbers and whole or decimal numbers.<br />
for example:
```YAML
myUniqueShape:
  shapeType: ellipse
  angularOffset:
    yaw: 90
    pitch: 0
    roll: 0
```
will spawn an ellipse rotated by 90°.

#### LinearOffset
This setting is similar to angularOffset but instead of rotating it moves your shape. To use it add a key called `linearOffset:` and set its x, y, and z values. You can use both positive and negative numbers and whole or decimal numbers.<br />
for example:
```YAML
myUniqueShape:
  shapeType: ellipse
  linearOffset:
    x: 90
    y: 0
    z: 0
```
will spawn an ellipse moved by 90 blocks along the x axis.

### Ellipse
An ellipse has 2 custom settings being radiusX and the radiusY. These can be set to any positive decimale number.<br />
![](https://github.com/Lolboer9999999/MCparticlePlugin/blob/main/wiki_Images/ellipse.png)<br />
for example:
```YAML
myUniqueShape:
  shapeType: ellipse
  radiusX: 4
  radiusY: 4
```
will spawn a circle with a radius of 4.<br />

### Polygon
A polygon has 2 extra settings its radius and the amount of vertices/sides. These can be set to any positive decimale number.<br />
![](https://github.com/Lolboer9999999/MCparticlePlugin/blob/main/wiki_Images/polygon.png)<br />
When using a polygon the value of the key `amount:` will define the amount of particles on each side of the polygon instead of the total amount.
These values can be set by adding the keys `vertices:` and `radius:`.<br />
for example:
```YAML
myUniqueShape:
  shapeType: polygon
  amount: 5
  radius: 4
  vertices: 5
```
will generate a pentagon with a radius of 5 with 5 particles on each side.

### Sphere
A sphere is easy to use and only requires one extra setting and that's its radius. The radius can be set by adding the key `radius:` wich can be set to any positive decimal number and has a default value of 1.<br />
for example:
```YAML
myUniqueShape:
  shapeType: sphere
  radius: 3
```
will spawn a sphere with a radius of 3.
### Torus
Homer Simpsons favorite shape is the torus, to create one all you have to do is set its toroidal radius (R), its poloidal (r) radius and the density.<br />
![](https://github.com/Lolboer9999999/MCparticlePlugin/blob/main/wiki_Images/torus.png)<br />
To do this add the keys `toroidalRadius:`, `poloidalRadius` and `density`. These can be set to any positive decimale number.<br />
for example:
```YAML
myUniqueShape:
  shapeType: torus
  toroidalRadius: 3
  poloidalRadius: 0.5
  density: 1
```
will generate a torus with an outer radius of 3.5 and an inner radius of 2.5.
### Orbits
Orbits are very useful to make you shapes more dynamic. Each base shape can be used as path for an orbit. To do this add the key `isOrbit:` and set it to true. When using orbits there are a few extra settings to acces these add the key `orbitSettings:` and add them under there. One of the settings is the period this is the amount of ticks it will take to go from start to finish of the selected shape. The other setting is the type of orbit, the types you can use are listed below.<br />

* **loop**, this is the default value, when the orbit reaches the end of the shape it will start from the beginning.
* **bounce**, similar to loop but instead of starting over when it reaches the end of the shape it will go in the reverse direction.
* **grow**, this will slowly generate a shape with the period as the amount of particles.
* **growLoop**, the same as grow but when it's done it will delete the shape and start over.
* **shrink**, the reverse of grow.
* **shrinkLoop**, the reverse of growLoop.
* **pulse**, a combination of growLoop and shrinkLoop,the shape will grow to it's full size and when it's done it will shrink back to nothing.<br />
for example
```YAML
myUniqueShape:
  shapeType: ellipse
  isOrbit: true
  orbitSettings:
    period: 100
    type: grow
```
will gradually generate an ellipse.

## Shape trees
Shape trees are used to combine shapes into complex effects to make one you have to follow a specific syntax. To make a shape you first need to create a .yml file, you can have multiple and it can be called anything you want, and place it in a folder called `shapeTrees` at `./plugins/Minimap/shapeTrees/yourFile.yml.`
The config file uses the .yml structure more info on how to use that can be found [here](https://github.com/Animosity/CraftIRC/wiki/Complete-idiot%27s-introduction-to-yaml).
In your file you need to add a key called `ShapeTrees:` this will hold all the different shapetrees you make.<br />
A shape tree can be visualized using a mindmap. When making a shape tree you first add a key with the unique name of your tree and then add the key `list:` under it.<br />
for example:
```YAML
Shapetrees:
  myUniqueTree:
    list:
```
In the list you add all the base shapes you want to use in the effect. When adding them side by side you need to seperate them using a semicolon ";".
When expanding down you basically add the new shape to every point of the old one so if you for example have a circle of 6 points and you add another circle below that you will get 6 circles at the location of the points of the first one. It is also possible to branch, to do that you add 2 shapes next to each other devided by a comma ",". **You can never have more or less semicolons on a lower line than the amount of semicolons and commas of the line above combined**.<br />
for example:
```YAML
Shapetrees:
  myUniqueTree:
    list:
      - myCircle1,myPolygon1
      - mySphere1;mySphere2,myTorus1
```
will create an effect where mySphere1 is placed in the shape of myCircle1 and where mySphere2 and myTorus1 are both placed at the same locations defined by myPolygon1.<br />
If you now only want to add a shape to lets say myTorus1 you can use a point "." (or any other non empty character(s) that is not used as the name of a shape) instead of a shape to indicate the end of a branch.<br />
like this:
```YAML
Shapetrees:
  myUniqueTree:
    list:
      - myCircle1,myPolygon1
      - mySphere1;mySphere2,myTorus1
      - .;.;myExtraShape
```

