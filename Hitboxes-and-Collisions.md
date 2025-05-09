We are implementing damage hitboxes and physics hitboxes separately, following the general process outlined in this [YouTube video](https://youtu.be/vDbEfmPcv-Q).
### Collision Layers
Godot has 32 built-in collision layers, and a matching set of masks. The collision layer represents what type of object the scene is, while the collision mask represents the types of objects the scene can collide with.
We will be using the layers as follows:
1. World
2. Player
3. Mob
4. Player Hitbox
5. Mob Hitbox
6. Player Hurtbox
7. Mob Hurtbox
8. Leylines
9. Projectiles

### Physics Hitboxes/collisions
These will be managed by using either a CollisionShape2D or a CollisionPolygon2D as a direct child node of the scene in question. This will be set to the appropriate collision layer of the type of object the scene represents (World, Player, Mob, etc), with the collision mask set to collide with the world and other creatures as appropriate.
This will make use of the first 3 collision layers: World; Player; and Mob; as well as layers 8 & 9 for leylines and projectiles.

### Damage Hitboxes
A brief note on collision masks & layers:   
&nbsp;&nbsp;&nbsp;From the perspective of the CollisionArea2D: a **_layer_** is where I am, while a **_mask_** is where I'm looking.   
&nbsp;&nbsp;&nbsp;Remember that layers and masks must always be set in pairs. For example, an Octopus' hurtbox will be on layer 7 with mask 4, while the corresponding player hitbox will be on layer 4 with mask 7.

The player and all creatures will have a _hurtbox_ which is the area where they can be damaged, which will be represented by instancing a Hurtbox.tscn child within the creature's scene. The Hurtbox consists of an Area2D with a CollisionPolygon2D child and will have either the Player Hurtbox or Mob Hurtbox collision layer turned on, as appropriate. Additionally, make sure to set the collision masks for each type of hitbox that should hit the hurtbox.
The hurtbox will detect hits using the ``area_entered`` signal, which will be listened for by the parent creature.
Larger or more complex creatures can potentially have multiple hurtboxes representing different parts of the creature (think eyes, limbs, etc).

Whenever a player or creature attacks, a _hitbox_ will be briefly enabled as part of the attack animation. The hitbox will be on either the Player Hitbox or Mob hitbox layer (again, based on the type of creature), and it will have the Player and/or Mob Hurtbox masks enabled. This will allow it to collide with the hurtbox of the target and register the hit.
Hitboxes will be created by instancing a Hitbox.tscn as a child of the parent scene. Like the Hurtbox, the Hitbox consists of an Area2D with a child CollisionPolygon2D.