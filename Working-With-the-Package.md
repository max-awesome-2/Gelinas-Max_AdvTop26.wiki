
See the sample scene for a demonstration of all the elements necessary to use Hyperchain with a custom player object.

## The Player Object

Your player object needs to inherit HCPlayer and have a 2D collider and Rigidbody2D (ideally kinematic). This is all.

## Custom Sprites

## Animations

## Adding New Entity Types

Look at the Spawner object. This object contains pools which define what kinds of entity prefabs the framework is able to spawn.

To add a new entity type, simply create a prefab that has the HCEntityInstance script attached.