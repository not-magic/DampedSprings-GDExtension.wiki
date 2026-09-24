# DampedSpringParameters

**Inherits:** `Resource`

Tuning (response time and damping) for a damped spring, shared by [DampedSpring](./DampedSpring), [DampedSpring2D](./DampedSpring2D), and [DampedSpring3D](./DampedSpring3D).

## Description

A **Resource** holding how quickly a damped spring responds ([time](#member-time)) and whether it overshoots, settles cleanly, or lags behind ([damping](#member-damping)). It doesn't hold any spring state itself. That state lives on [DampedSpring](./DampedSpring), [DampedSpring2D](./DampedSpring2D), or [DampedSpring3D](./DampedSpring3D), which read a [DampedSpringParameters](./DampedSpringParameters) resource every time their `update()` method is called.

		Because it's a plain, stateless **Resource**, one [DampedSpringParameters](./DampedSpringParameters) can be shared by many spring instances that should all move with the same feel -- for example, every draggable UI element in a menu using the same "snappy" tuning.

## Tutorials

- [DampedSprings-GDExtension](https://github.com/not-magic/DampedSprings-GDExtension#readme)

## Properties

| Type | Name | Default | Description |
|------|------|---------|-------------|
| `float` | <a name="member-damping"></a>damping | `0.0` | How overdamped or underdamped the spring is, clamped to the range `[-0.9, 0.9]`. `0.0` is critically damped: the fastest response that doesn't overshoot the target. Positive values are increasingly overdamped, which gives a sluggish feeling (good for camera movement). Negative values are increasingly underdamped: the spring oscillates and overshoots its target, good for things like drone following. |
| `float` | <a name="member-damping_constant"></a>damping_constant | `8.0` | Read-only. The `c` coefficient (mass = 1) derived from [time](#member-time) and [damping](#member-damping) by [setup](#method-setup), for the formula `F = -k*(value - target) - c*velocity`. Recomputed automatically whenever [time](#member-time) or [damping](#member-damping) changes; exposed so it can be read directly, e.g. to pass into [update_constants](./DampedSpring#method-update_constants) or blend it by hand. |
| `float` | <a name="member-spring_constant"></a>spring_constant | `16.0` | Read-only. The `k` coefficient (mass = 1) derived from [time](#member-time) and [damping](#member-damping) by [setup](#method-setup), for the formula `F = -k*(value - target) - c*velocity`. Recomputed automatically whenever [time](#member-time) or [damping](#member-damping) changes; exposed so it can be read directly, e.g. to pass into [update_constants](./DampedSpring#method-update_constants) or blend it by hand. |
| `float` | <a name="member-time"></a>time | `1.0` | How long the spring takes to respond, in seconds. Its precise meaning depends on [damping](#member-damping): for a critically damped or overdamped spring ([damping](#member-damping) `>= 0.0`), it's an approximate duration for the spring to settle near its target; for an underdamped spring ([damping](#member-damping) `< 0.0`), it's the time until the spring reaches its first peak overshoot. Clamped to a small positive minimum. |

## Methods

<a name="method-setup"></a>
### setup

`void` **setup**(`float` p_time, `float` p_damping)

Sets [time](#member-time) and [damping](#member-damping) together and recomputes the spring's internal coefficients once. Prefer this over setting [time](#member-time) and [damping](#member-damping) separately when changing both, since each of those setters also triggers its own recomputation.
