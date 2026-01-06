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

## Formulas
You can adjust the parameter points of the config files. For example, if you want to cool down your world, you can make all the biomes spawn at higher temperatures. So snow biomes will now spawn at default temperatures, moderate biomes at high temperatures, and deserts can't spawn anymore. To do this, use the following formula:

```yml
main_shape:
  temperature:
    formula: f(x) = sum(x, 1)
```

This adds 1 to the spawning temperature of all biomes.

Within the formula, you *cannot* use common symbols such as +, -, * or /. The parser of the plugin is not advanced enough. Instead, you have to do everything using functions, such as `sum` in the above example. The following functions are available:

* `abs(a)` - absolute number, so -3 becomes 3.
* `exp(a)` - the exponent, so 4 becomes `e^4`, with `e` being Euler's number.
* `sign(a)` - results in -1 if `a` is negative, 1 if `a` is positive, and 0 if `a` is zero.
* `sqrt(a)` - square root of `a`.
* `square(a)` - `a`-squared, so `a * a`.

* `sum(a, b)` - calculates `a + b`. `add` is an alias of `sum`.
* `sub(a, b)` - calculates `a - b`.
* `mul(a, b)` - calculates `a * b`.
* `div(a, b)`
* `pow(a, b)`
* `min(a, b)` - returns the lowest number (closest to negative infinity) of both numbers.
* `max(a, b)`
* `mean(a, b)` - returns `(a + b)/2)`

* `clamp(a, low, high)` - if `a` is lower than `low`, `low` is returned. Similar for `high`.
* `gauss(x, mean, stdev)` - calculates the value of `x` on the bell curve defined by `mean` and `stdev`.
* `median(a, b, c)` - calculates the middle value of the three inputs, after sorting them.