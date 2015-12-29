* Confusingly enough, the physics system is called Bullet.
* A BulletAppState object contains the state of all Bullet objects. 
* All physics-enabled objects are contained within the PhysicsSpace within the BulletAppState (`bulletAppState.getPhysicsSpace()`).
* PhysicsSpace has parameters such as Gravity, physics Accuracy (lower value = better accuracy) and so on.
* For each object, a CollisionShape defines the shape they use for physics.
* CompoundShape consist of several other shapes mashed together.
* For each object, a PhysicsControl controls how the object reacts to collisions.
* PhysicsControls are typically attached to Nodes and to the BulletAppState.
* PhysicsControls persist even if the Spatial it is attached to is removed. Use `PhysicsSpace.remove(object)` or `object.setEnabled(false)` to remove from PhysicsSpace.
* Optional: If collisions should generate responses, define a custom PhysicsControl that implements PhysicsCollisionListener. This contains a function `collision(PhysicsCollisionEvent){}` that is called when object collides.
* Collisions happen between Object A and B. There's no knowing which object is which beforehand.
* Data can be collected from the collision if desired.
* Using `bulletAppState.getPhysicsSpace().enableDebug(assetManager)` allows you to see collision shapes.

For more info, see [jme3:advanced:physics](http://wiki.jmonkeyengine.org/doku.php/jme3:advanced:physics) and [jme3:advanced_physics_listeners](http://wiki.jmonkeyengine.org/doku.php/jme3:advanced:physics_listeners).