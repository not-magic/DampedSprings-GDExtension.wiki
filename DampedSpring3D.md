# DampedSpring3D

**Inherits:** `Object`

A damped spring that smooths a **Vector3** value toward a target.

## Description

Holds only the [velocity](#member-velocity) state needed to continue a damped-spring simulation from one call to [update](#method-update) to the next. [DampedSpring3D](./DampedSpring3D) doesn't store the spring's current value or target itself -- both are passed into [update](#method-update) each time, along with a [DampedSpringParameters](./DampedSpringParameters) resource describing how the spring should respond.
		This lets a single [DampedSpring3D](./DampedSpring3D) instance be reused for different values and targets, and lets one [DampedSpringParameters](./DampedSpringParameters) resource be shared by many springs at once. A common use is smoothing a **Node3D**'s **Node3D.position** toward some target position, as in a camera or drag-and-follow effect.
		See also [DampedSpring](./DampedSpring) and [DampedSpring2D](./DampedSpring2D) for the **float**/**Vector2** equivalents.
		
```

		var spring := DampedSpring3D.new()
		@export var spring_params: DampedSpringParameters

		func _process(delta: float) -> void:
		    follower.position = spring.update(delta, follower.position, target.position, spring_params)
		
```

## Tutorials

- [DampedSprings-GDExtension](https://github.com/not-magic/DampedSprings-GDExtension#readme)

## Properties

| Type | Name | Default | Description |
|------|------|---------|-------------|
| `Vector3` | <a name="member-velocity"></a>velocity | `Vector3(0, 0, 0)` | The spring's current rate of change, advanced in place by [update](#method-update). Usually left for [update](#method-update) to manage; can be read or set directly to inspect the spring's momentum, reset it, or give it an initial velocity. |

## Methods

<a name="method-update"></a>
### update

`Vector3` **update**(`float` delta, `Vector3` value, `Vector3` target_value, `DampedSpringParameters` parameters)

Advances the spring's internal [velocity](#member-velocity) by [param delta] seconds and returns the new value, moving [param value] toward [param target_value] according to [param parameters]'s [time](./DampedSpringParameters#member-time) and [damping](./DampedSpringParameters#member-damping). Call this once per frame (or physics tick), passing in the value returned by the previous call as [param value].
				If [param parameters] is `null`, [velocity](#member-velocity) is left unchanged and [param value] is returned as-is.
