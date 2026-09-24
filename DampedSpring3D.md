# DampedSpring3D

**Inherits:** `Object`

A damped spring that smooths a **Vector3** value toward a target.

## Description

A spring instance. You should create and update one spring instance for each value you wish to smooth.

		See also [DampedSpring](./DampedSpring) and [DampedSpring2D](./DampedSpring2D) for the **float**/**Vector2** equivalents.

## Tutorials

```gdscript

		var spring := DampedSpring3D.new()
		@export var spring_params: DampedSpringParameters

		func _process(delta: float) -> void:
		    follower.position = spring.update(delta, follower.position, target.position, spring_params)
		
```

## Properties

| Type | Name | Default | Description |
|------|------|---------|-------------|
| `Vector3` | <a name="member-velocity"></a>velocity | `Vector3(0, 0, 0)` | The spring's current rate of change, advanced in place by [update](#method-update). Usually left for [update](#method-update) to manage; can be read or set directly to inspect the spring's momentum, reset it, or give it an initial velocity. |

## Methods

<a name="method-update"></a>
### update

`Vector3` **update**(`float` delta, `Vector3` value, `Vector3` target_value, `DampedSpringParameters` parameters)

Updates the spring inertia state, and returns a new value.

				Call this once per frame (or physics tick), passing in the value returned by the previous call as [param value].
				If [param parameters] is `null`, [velocity](#member-velocity) is left unchanged and [param value] is returned as-is.

<a name="method-update_blend"></a>
### update_blend

`Vector3` **update_blend**(`float` delta, `Vector3` value, `Vector3` target_value, `DampedSpringParameters` parameters_a, `DampedSpringParameters` parameters_b, `float` weight)

Like [update](#method-update), but blends smoothly between two [DampedSpringParameters](./DampedSpringParameters) tunings instead of using just one: the spring/damping constants used for this step are linearly interpolated between [param parameters_a] and [param parameters_b] by [param weight] (`0.0` = fully [param parameters_a], `1.0` = fully [param parameters_b]). Useful for crossfading between two "feels" (e.g. a relaxed and a snappy tuning) over time, rather than jumping between them.

				If either [param parameters_a] or [param parameters_b] is `null`, [velocity](#member-velocity) is left unchanged and [param value] is returned as-is.

<a name="method-update_constants"></a>
### update_constants

`Vector3` **update_constants**(`float` delta, `Vector3` value, `Vector3` target_value, `float` spring_constant, `float` damping_constant)

Like [update](#method-update), but takes the spring's [param spring_constant]/[param damping_constant] coefficients directly instead of a [DampedSpringParameters](./DampedSpringParameters) resource -- e.g. [spring_constant](./DampedSpringParameters#member-spring_constant)/[damping_constant](./DampedSpringParameters#member-damping_constant), or values computed/blended by the caller.

				This method is added for advanced manual spring blending use cases, or if you wish to specify damped spring parameters in a different way.
