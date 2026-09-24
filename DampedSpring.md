# DampedSpring

**Inherits:** `Object`

A damped spring that smooths a [float] value toward a target.

## Description

Holds only the [member velocity] state needed to continue a damped-spring simulation from one call to [method update] to the next. [DampedSpring] doesn't store the spring's current value or target itself -- both are passed into [method update] each time, along with a [DampedSpringParameters] resource describing how the spring should respond.
		This lets a single [DampedSpring](./DampedSpring) instance be reused for different values and targets, and lets one [DampedSpringParameters] resource be shared by many springs at once.
		See also [DampedSpring2D] and [DampedSpring3D](./DampedSpring3D) for the [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)/[Vector3](https://docs.godotengine.org/en/stable/classes/class_vector3.html) equivalents.
		
```

		var spring := DampedSpring.new()
		var spring_params := DampedSpringParameters.new()
		var value := 0.0

		func _process(delta: float) -> void:
		    value = spring.update(delta, value, target_value, spring_params)
		
```

## Tutorials

- [DampedSprings-GDExtension](https://github.com/not-magic/DampedSprings-GDExtension#readme)

## Properties

| Type | Name | Default | Description |
|------|------|---------|-------------|
| `float` | velocity | `0.0` | The spring's current rate of change, advanced in place by [method update]. Usually left for [method update] to manage; can be read or set directly to inspect the spring's momentum, reset it, or give it an initial velocity. |

## Methods

### update

`float` **update**(`float` delta, `float` value, `float` target_value, `DampedSpringParameters` parameters)

Advances the spring's internal [member velocity] by [param delta] seconds and returns the new value, moving [param value] toward [param target_value] according to [param parameters]'s [member DampedSpringParameters.time] and [member DampedSpringParameters.damping]. Call this once per frame (or physics tick), passing in the value returned by the previous call as [param value].
				If [param parameters] is `null`, [member velocity] is left unchanged and [param value] is returned as-is.
