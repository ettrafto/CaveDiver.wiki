We are implementing damage hitboxes and physics hitboxes separately, following the general process outlined in this [YouTube video](https://youtu.be/vDbEfmPcv-Q).
### Collision Layers
Godot has 16 built-in collision layers, and a matching set of masks. The collision layer represents what type of object the scene is, while the collision mask represents the types of objects the scene can collide with.
We will be using the layers as follows:
1. World
2. Player
3. Mob
4. Player Hurtbox
5. Mob Hurtbox

### Physics Hitboxes/collisions
These will be managed by using either a CollisionShape2D or a CollisionPolygon2D as a direct child node of the scene in question. This will be set to the appropriate collision layer of the type of object the scene represents (World, Player, Mob, etc), with the collision mask set to collide with the world and other creatures as appropriate.
This will make use of the first 3 collision layers: World; Player; and Mob.

### Damage Hitboxes
The player and all creatures will have a _hurtbox_ which is the area where they can be damaged, which will be represented by instancing a Hurtbox.tscn child within the creature's scene. The Hurtbox consists of an Area2D with a CollisionPolygon2D child and will have either the Player or Mob collision layer turned on, as appropriate. Note that the hurtbox won't have any collision masks turned on.
The hurtbox will detect hits using the ``area_entered`` signal, which will be listened for by the parent creature.
Larger or more complex creatures can potentially have multiple hurtboxes representing different parts of the creature (think eyes, limbs, etc).

Whenever a player or creature attacks, a _hitbox_ will be briefly enabled as part of the attack animation. The hitbox will not be on any collision layer, but it will have the Player and/or Mob Hurtbox masks enabled. This will allow it to collide with the hurtbox of the target and register the hit.
Hitboxes will be created by instancing a Hitbox.tscn as a child of the parent scene. Like the Hurtbox, the Hitbox consists of an Area2D with a child CollisionPolygon2D.