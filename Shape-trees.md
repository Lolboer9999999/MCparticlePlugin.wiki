# Shape trees
Shape trees are used to combine [shapes](https://github.com/Lolboer9999999/MCparticlePlugin/wiki/Shapes) into complex effects and to make one you have to follow a specific syntax. To make a shapetree you first need to create a .yml file, you can have multiple and it can be called anything you want, and place it in a folder called `shapeTrees` at `./plugins/Minimap/shapeTrees/yourFile.yml.`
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

