`clock` is the heartbeat of Loopin applications.

# Properties

## /clock/mode 
The clock may run in three modes, depending on the application:
- `sync` - *default* - Synchronize Loopin's clock to wall time. Each frame, `time` will advance by the elapsed time since the last frame advance, multiplied by `speed`. This should allow animations to run at a constant speed, regardless of the actually rendering frame rate.
- `async` - `time` will advance by exactly `1 / rate * speed` every frame, regardless of how long the previous frame actually took to render.
- `step` - The same as `async`, except that the frame is *NOT* automatically advanced. To advance the frame, `/clock/advance/` must be triggered. This mode is designed for applications where Loopin is used for non-realtime rendering, where certain operations ( such as saving images ) must conclude before the next frame is rendered.

## /clock/rate
Default: `60.0` The target frame rate of the Loopin application, in frames per second. When the clock is running in `sync` mode, this value is not used to calculate frame deltas. 

## /clock/speed 
Default: `1.0` 
The global speed of the clock. Deltas to `time` are always multiplied by this value. Allows you to speed up and slow down most Loopin animations.

## /clock/time 
The global time of the clock, in seconds. Starts at `0.0`.

## /clock/index 
The integer index of the current frame. Starts at `0`. This is incremented by exactly `1` every time the clock advances. Some [[plugins|plugin]] may consider this value to be a unique reference to a rendered frame, so it should be edited with caution.

## /clock/advance
Any truthy value sent to this path will advance the clock a single frame when the clock is in `step` mode. 

# Uniforms
The following uniforms are applied globally to all [[shaders|Shader]]:
- `float clockTime` - The clock's current `time`.
- `int clockIndex` - The current frame `index`.
- `float clockSpeed` - The clock's `speed`.

# Stability 
**Somewhat stable.** I'm happy with how this element operates and its properties. The names `sync` and `async` could potentially be confusing, and may be replaced if I think of something new. Almost certainly the events being sent by this element will change.