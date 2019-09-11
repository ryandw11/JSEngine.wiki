There are two ways to handle collision in JSEngine 3D and 2D.
# Collider Class
**(Currently Collider3D and Collider), will be changed to just be changed to collider in a future update. (In 3D mode collsion between UI elements would be UICollider**
```js
Collider.isColliding(obj1, obj2);
```

# Collision System
JSEngine 1.1.0 introduces a new way to add in collision. The collider system just returns true or false if an object is colliding, no direction is given. Using the collision system the engine keeps track of the objects and automatically handles collision between object. In order for objects to collide, all objects you want to have collision must have some kind of collision system enabled.
## Enabling a Collision System.
To enable a collision system just do
```js
obj.setCollision();
```
## BoxCollider
The BoxCollider is a pre-made type of collision system. Despite its name the BoxCollider works based of off Point based calculation than a box. So it works decently with spheres and other objects. The BoxCollider works by calculating the change in position.   
To add the BoxCollider to an object just do
```js
obj.setCollision(new BoxCollider());
```

## Custom Collision Systems
To be added...
