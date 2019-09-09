JSEngine has a system called scenes to make games which have multiple levels easier. The Scene class is available in both the 2D and 3D engines.

## Using Scenes
To use scene first create a class with the name of your scene. An example would be `Level1`. Then make the class extend Scene.
```js
class Level1 extends Scene {
}
```
Then you want to put in a constructor that has the `super()` method at the top with no arguments.
```js
constructor(){
    super();
}
```
Then you can add any objects you want to it. (Note: Scenes cannot contain both UI and 3D elements in 3D mode.)
```js
this.add(new Cube(new Vector3D(1, 1, 1)));
```
All together it would look like this:
```js
class Level1 extends Scene {
    constructor(){
        super();
        this.add(new Cube(new Vector3D(1, 1, 1)));
    }
}
```
Then to set it you use `GameEngine.setScene(new Level1())` or `tre.setScene(new Level1())` (Note: The 3D version is not a static method.)
## Updating a Scene
Updating a scene is very simple if you have the instance of the scene saved in a variable. (Note: If you want to update scenes it is recommended to not store it as `const`)
You can use `add()` or `remove()` on the scene to add and remove objects.
```js
var lvl1 = new Level1();
lvl1.add(new Cube(new Vector3D(1, 1, 1)));
lvl1.remove(...);
```
## Just using the Scene class.
You can just do
```js
var lvl1 = new Scene();
lvl1.add(new Cube(new Vector3D(1, 1, 1)));
tre.setScene(lvl1);
```
The above achieves the same as the class except you can't add custom methods.