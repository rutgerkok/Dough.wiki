This page provides a short overview of the height settings of TerrainControl, and their corresponding setting in Dough. Not all features of TerrainControl have been ported over yet. Especially the absence of `SmoothRadius` and `CustomHeightControl` is annoying. No automatic conversion is available.

## World settings

`FractureHorizontal`: replaced by `coordinate_scale`. If `FractureHorizontal` is negative, then `coordinate_scale = 684.412 / (1 - FractureHorizontal)`, else `coordinate_scale = 684.412 * (1 + FractureHorizontal)`.

`FractureVertical`: replaced by `height_scale`. If `FractureVertical` is negative, then `height_scale = 684.412 / (1 - FractureVertical)`, else `height_scale = 684.412 * (1 + FractureVertical)`.

`WorldHeightScaleBits` and `WorldHeightCapBits`: gone, no replacement

## Biome settings
`MaxAverageHeight` and `MaxAverageDepth`: gone, no replacement

`BiomeHeight`: renamed to `base_height`

`BiomeVolatility`: renamed to `height_variation`

`SmoothRadius`: gone, no replacement

`Volatility1`: replaced by `lower_limit_scale`. If `Volatility1` was negative, then `lower_limit_scale = 512 * (1 - Volatility1)`. Else, `lower_limit_scale = 512 / (1 + Volatility1)`. The old default value was 0, the new default value is 512.

`Volatility2`: replaced by `upper_limit_scale`. If `Volatility2` was negative, then `upper_limit_scale = 512 * (1 - Volatility2)`. Else, `upper_limit_scale = 512 / (1 + Volatility2)`. The old default value was 0, the new default value is 512.

`VolatilityWeight1`: replaced by `lower_limit_scale_weight`. Conversion: `lower_limit_scale_weight = (VolatilityWeight1 - 0.5) * 24`. The old default value was 0.5, the new default value is 0.

`VolatilityWeight2`: replaced by `upper_limit_scale_weight`. Conversion: `upper_limit_scale_weight = (0.5 - VolatilityWeight2) * 24`. The old default value was 0.45, the new default value is 1.2.

`DisableBiomeHeight: false`: gone, but you can set `base_size = 0` for a similar effect.

`CustomHeightControl`: gone, but you can play around with `base_size` for a similar effect.

