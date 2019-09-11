First you must import the 3D engine
```js
import * as jsengine from '../node_modules/rjsengine/JSEngine3D.js';
```
**Notice: For this tutorial page the jsengine.Class will be left off**
## Starting the 3D engine.
You need to create an instance of the ThreeEngine class. It is recommended to store it in a `const` variable.
```js
const tre = new ThreeEngine();
```
Then you start it using the `start()` method
```js
const tre = new ThreeEngine();
tre.start();
```
That auto creates a scene the size of the page.

## 3D Objects
Currently only basic 3D objects can be used (Cube and Sphere).
Making a cube
```js
var cube = new Cube(new Vector3D(1, 1, 1));
```
The first parameter of Cube is the size of it in the x, y, and z directions. The second parameter is the material data. It is mostly used for color data. Ex `{color: [some hex color code]}`  
  
To create a sphere use:
```js
var sphere = new Sphere(0.5, 10, 10);
```
The first parameter is the radius, then the second is the number of segments for the width. The third parameter is the number of segments for the height. The 4th parameter would be the material data like the cube.
### Setting the position
To set the position of an object just use
```js
cube.setPosition(1, 1, 1); //Or
cube.SetPosition(new Vector3D(1, 1, 1));
```
### Displaying the Object
**Note: This is only done if the object is not in a scene**
```js
cube.show();
```
To hide the object you can do
```js
cube.hide();
```
  
Objects can also be added using the Object manager  
```js
ObjectManager.add(cube);
```


### Further information
All objects can be chained. For example the following code works and the cube data is stored in the cube variable.
```js
var cube = new Cube(new Vector3D(1, 1, 1)).setPosition(20, 4, 2).show();
```
