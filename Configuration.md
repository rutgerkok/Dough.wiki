The default configuration file:

```yaml
main_shape:
  continentalness:
    # Adjustment of continentalness for biomes and landmass. For example, use 'f(x) =
    # sub(x, 0.1)' to subtract 0.1 from the original value, making all biomes generate
    # at lower continentalness, therefore generating more landmass. More complicated
    # formulas are also possible. This example adds a little bump around -0.2, so the
    # formerly coastal areas turn into oceans, while leaving the extreme values
    # unchanged: 'f(x) = sum(x, mul(0.2, gauss(x, -0.2, 0.3)))'
    formula: f(x) = sum(x, mul(0.2, gauss(x, -0.2, 0.3)))
    # Noise values for the continentalness, to increase/decrease bumpyness. If not
    # set, the default Minecraft values are used. See
    # https://misode.github.io/worldgen/noise/ for more information and presets. If
    # the world is set to large biomes, the first octave is decreased by 2
    # automatically.
    noise:
      amplitudes: DEFAULT
      first_octave: DEFAULT
  erosion:
    # Adjustment for erosion noise.
    formula: f(x) = x
    # Noise values for the erosion.
    noise:
      amplitudes: DEFAULT
      first_octave: DEFAULT
  temperature:
    # Adjustment for temperature noise.
    formula: f(x) = x
    # Noise values for the temperature.
    noise:
      amplitudes: DEFAULT
      first_octave: DEFAULT
  humidity:
    # Adjustment for humidity noise.
    formula: f(x) = x
    # Noise values for the humidity. Actually stored as "vegetation" in the noise
    # settings folder of a datapack.
    noise:
      amplitudes: DEFAULT
      first_octave: DEFAULT
  weirdness:
    # Adjustment for weirdness noise.
    formula: f(x) = x
    # Noise values for the weirdness. Actually stored as "ridge" in the noise settings
    # folder of a datapack. Unlike for these other noises, no changes are made for
    # large biomes.
    noise:
      amplitudes: DEFAULT
      first_octave: DEFAULT
```