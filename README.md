# SpringBody2D

A Godot 4 GDExtension plugin that adds a `SpringBody2D` node that compresses and then releases RigidBody2D objects with only a few parameters.

All you need to do is install it into your addons folder from here or the asset store/library and insert a CollisionPolygon2D as a child of SpringBody2D to make any bounce you want!

#### Please star the repo it really does help!!!

## Parameters

| Property | Default | Effect |
|----------|----------------|----------------------|
| `release_magnitude` | `5` | Stronger bounce |
| `max_force` | `500` | Raises the ceiling on impulse magnitude |
| `min_buildup` | `150` | More buildup required before release triggers |
| `threshold` | `0.3` | Responds to more glancing hits |
| `growth_mult` | `3` | Faster energy accumulation during compression |
| `normal_weight` | `0.8` | Closer to 1 = more mirror-like reflection |

![demo](https://github.com/user-attachments/assets/012780b7-403e-4426-b8b7-e1792f3fcb8d)
