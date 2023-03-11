# Custom shapes
When creating an effect there may be scenarios where the [base shapes](https://github.com/Lolboer9999999/MCparticlePlugin/wiki/Shapes) are not enough to do whatever your trying. In that case custom shapes is what your looking for as they can be anything you want. Making one is exactly the same as regular base shapes so this part of the guide will only explain the extra settings you need to add.<br />
### Settings
There are four extra settings when making a custom shape `customVectorSeparator`, `customValueSeparator`, `isAnimated` and `customVectorArray`.<br />
for example:
```
Shapes:
  yourCustomShape:
    shapeType: customShape
    particles:
      - yourParticleEffect
    isOrbit: false
    angularOffset:
      roll: 0
      pitch: 0
      yaw: 0
    linearOffset:
      roll: 0
      pitch: 0
      yaw: 0
    customVectorSeparator: ;
    customValueSeparator: ","
    isAnimated: false
    customVectorArray:
      - 0,0,0;1,1,1;2,2,2;3,3,3;4,4,4
      - frame2
      - frame3
      - etc...
```
will create a custom shape in the form of a line.<br />

#### customVectorArray
The most important part of a custom shape is the vector array, in this part you will put the data that will describe what your shape looks like and it will replace the key `amount`. To do so you need to enter a collection of vectors where each vector describes a point on your shape where particles will spawn. In the example above it is a line. Since randomly guessing where a point should go is not very conveniënt it is possible to use any graphing software you want (or even a calculator) that can display a collection of points and then simply copy those over. Alternatively it is possible to use blender in combination with a simple tool i wrote to convert any 3d object to a custom shape, more on that here.

#### customVectorSeparator/customValueSeparator
When adding a vector array each vector and value needs to be separated by a unique character so that the plugin can know what each vector is. These characters default to semicolons `;` for vectors and commas `,` for values but they can be anything you want except points `.` (unless your data doesn't have decimals )so if you are copying data from other software you wont/barely have to edit it.

#### isAnimated
When adding a custom vector array it is even possible to animate it either by using isOrbit or by setting the key `isAnimated` to true. When doing the latter each vector array in the list will represent one frame of your animation and if it is set to false only the first frame will be used as your shape and the rest will be ignored. Setting `isAnimated` to true will also disable the use of `isOrbit`. When `isOrbit` is set to true and `isAnimated` is set to false the plugin will loop through the first array in the list based on your orbit settings.


## .obj to custom shape
As stated before there is also a tool that can be used to easily convert 3d objects to custom shapes. The tool can be found [here](https://github.com/Lolboer9999999/MCparticlePlugin/tree/main/objToVectorShape). You can either download the .exe or compile it yourself.
