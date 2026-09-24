# DampedSpringParameters

**Inherits:** `Resource`

Tuning (response time and damping) for a damped spring, shared by [DampedSpring](./DampedSpring), [DampedSpring2D](./DampedSpring2D), and [DampedSpring3D](./DampedSpring3D).

## Description

A **Resource** holding how quickly a damped spring responds ([time](#member-time)) and whether it overshoots, settles cleanly, or lags behind ([damping](#member-damping)). It doesn't hold any spring state itself: no current value, target, or velocity. That state lives on [DampedSpring](./DampedSpring), [DampedSpring2D](./DampedSpring2D), or [DampedSpring3D](./DampedSpring3D), which read a [DampedSpringParameters](./DampedSpringParameters) resource every time their `update()` method is called.
		Because it's a plain, stateless **Resource**, one [DampedSpringParameters](./DampedSpringParameters) can be shared by many spring instances that should all move with the same feel -- for example, every draggable UI element in a menu using the same "snappy" tuning.
		Use [setup](#method-setup) to change [time](#member-time) and [damping](#member-damping) together, or set them individually with [time](#member-time) and [damping](#member-damping).

## Tutorials

- [DampedSprings-GDExtension](https://github.com/not-magic/DampedSprings-GDExtension#readme)

## Properties

| Type | Name | Default | Description |
|------|------|---------|-------------|
| `float` | <a name="member-damping"></a>damping | `0.0` | How overdamped or underdamped the spring is, clamped to the range `[-0.9, 0.9]`. `0.0` is critically damped: the fastest response that doesn't overshoot the target. Positive values are increasingly overdamped, responding more slowly without any overshoot. Negative values are increasingly underdamped: the spring oscillates and overshoots its target, with the magnitude of [damping](#member-damping) approximating the overshoot as a fraction of the initial displacement (for example, `-0.5` overshoots the target by about 50% at its peak). |
| `float` | <a name="member-max_distance"></a>max_distance | `1000000000.0` | The furthest the spring's value is allowed to end up from its target, clamped in `update()` after each step. Defaults to an effectively unlimited `1e9`, so it has no effect unless lowered -- useful for capping how far a spring can overshoot or lag behind if `target_value` jumps a long way or `delta` spikes. Clamped to `>= 0.0`. |
| `float` | <a name="member-max_velocity"></a>max_velocity | `1000000000.0` | The fastest the spring's internal velocity is allowed to move, clamped in `update()` before it's used to advance the value. Defaults to an effectively unlimited `1e9`, so it has no effect unless lowered -- useful for capping runaway speed from a stiff spring or a large `delta`. Clamped to `>= 0.0`. |
| `float` | <a name="member-time"></a>time | `1.0` | How long the spring takes to respond, in seconds. Its precise meaning depends on [damping](#member-damping): for a critically damped or overdamped spring ([damping](#member-damping) `>= 0.0`), it's an approximate duration for the spring to settle near its target; for an underdamped spring ([damping](#member-damping) `< 0.0`), it's the time until the spring reaches its first peak overshoot. Clamped to a small positive minimum. |

## Methods

<a name="method-setup"></a>
### setup

`void` **setup**(`float` p_time, `float` p_damping)

Sets [time](#member-time) and [damping](#member-damping) together and recomputes the spring's internal coefficients once. Prefer this over setting [time](#member-time) and [damping](#member-damping) separately when changing both, since each of those setters also triggers its own recomputation.
