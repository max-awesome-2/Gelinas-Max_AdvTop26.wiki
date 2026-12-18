
See the sample scene for a demonstration of all the elements necessary to use Hyperchain with a custom player object.

## The Player Object

Making a custom player object is fairly simple. All it needs is:
* A script on it inheriting **HCPlayer**
* A 2D collider
* A kinematic Rigidbody2D
* A SpriteRenderer

## Custom Sprites
Custom sprites can be added into the folder Resources / Sprites. You can set the sprite of an entity with the SetSprite node.

## Animations
...

## Adding New Entity Types

Look at the Spawner object. This object contains pools which define what kinds of entity prefabs the framework is able to spawn.

[TODO: Update this when Spawner config has been replaced with a scriptableobject]

To add a new entity type, simply create a prefab that has the HCEntityInstance script attached, then add it as a pool item under the Spawner.