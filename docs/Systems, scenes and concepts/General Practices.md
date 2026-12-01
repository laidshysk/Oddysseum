
## World building and mechanics

All Entities have the structure of same order for its world collision shapes and other collision shapes:
	- root node
		- worldCollisionShape
		- Other collision objects(Area2D, etc)
meaning all entities at their root, the collisionObject2D's collision shape from which it can be obtained its the world collision shape

All items have the base structure of collision shapes:
	- root node
		- worldInteractionShape
		- other collision objects

A couple of considerations on collision shapes and collision masks for all the that there is.
	- Collision Layer 1 is reserved for Rigid objects such as walls and other stuff.
	- Collision Layer 1 is reserved also for worldCollision shapes that affect PhysicsBody2D, if an item/object/structure needs to use Area2D as root node, worldCollision shape of it will be in layer 1.
	- Collision Layer 5 is reserved for worldInteractionShapes of items that can be picked, weapons, chairs, armor, etc in the world. This layer its so the collision shapes of items can exists for them to detect the mouse over them to funtion.
	- Collision Layer 10 is reserved for any Entity/Player/Item/Object hitboxes, anything that needs a hitbox to be able to be attacked is in Layer 10.