# Shapes
When using this plugin you can make use of 4 basic shapes that can then be combined into intriguing and complex effects.
## Base Shapes
The four base shapes are Ellipses, polygons, spheres and toruses. Each of these have their own unique settings to define like: size, radius, etc.<br />
They also have a few common settings like the amount of particles or the rotation.
### Initial setup
To make a shape you first need to create a file called particle.yml and place it in a folder called skills at ./plugins/Minimap/skills/particle.yml.
The config file uses the .yml structure more info on how to use that can be found [here](https://github.com/Animosity/CraftIRC/wiki/Complete-idiot%27s-introduction-to-yaml).
In your file you need to add a key called `Shapes:` this will hold all the different shapes you make.

### Global settings
These are the settings that are used by every shape. First to make a shape you need to add a key with the unique name of your shape.<br />
for example:
```
Shapes:
  myUniqueShape:
```
Then the settings can be added underneath the name of your shape.
#### shapeType
This is one of the most important settings as this is where you chose what type of shape you want to use. Its values can be ellipse, polygon, sphere or torus (= not case sensitive).<br />
for example:
```
Shapes:
  myUniqueShape: 
    shapeType: ellipse
```
will create an ellipse.


### Ellipse
### Polygon
### Sphere
### Torus
### Orbits

## Shape trees