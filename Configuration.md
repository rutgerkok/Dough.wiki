Note: the description of most settings has been copied from the [Minecraft Wiki](https://minecraft.gamepedia.com/Customized). Hence, the contents on this page are licenced as [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/).

#### Main Noise Scale X
Recommended values: 1–5000  
Default value: 80  
Stretches the terrain along the x-axis
* Below default: Mountains are cut in Z-direction in slices. Levels have a long strip of land in the Z-direction.
* Above default: Mountains are smoother and wider in the Z-direction, more compact and have long, narrow edges in X-direction. Levels have a long strip of land in the X-direction.

#### Main Noise Scale Y
Recommended values: 1–5000  
Default value: 160  
Stretches the terrain along the y (height) axis.
* Below default: Mountains are being eroded in the lower areas and make large, shallow overhangs.
* Above default: Mountains are more compact, higher and less rugged. 

#### Main Noise Scale Z
Recommended values: 1–5000  
Default value: 80  
Stretches the terrain along the z-axis.
* Below default: Mountains are cut in the X-direction in slices. Levels have a long strip of land in the X-direction.
* Above default: Mountains have narrow slices in the Z-direction and are slightly compressed in the X-direction. Levels have a long strip of land in the Z-direction.

#### Depth Noise Scale X
Recommended values: 1–2000  
Default value: 200  
Creates more variations and abrupt changes in the height of the terrain along the x-axis.
* Below default: Only minimal differences.
* Above default: Longer edges in Z-direction.

#### Depth Noise Scale Z
Recommended values: 1–2000  
Default value: 200  
Creates more variations and abrupt changes in the height of the terrain along the z-axis.
* Below default: Only minimal differences.
* Above default: Longer edges in X-direction.

#### Depth Noise Exponent
Recommended values: 0.01–20  
Default value: 0.5  
Customizes the size of random shapes that appear in world generation
* Below default: Only minimal differences.
* Above default: Only minor differences.

#### Depth Base Size
Recommended values: 1–25  
Default value: 8.5  
Decides at which height the surface is generated, before anything else is manipulated. But unlike a stretch effect, this gives more ground to be manipulated. Any change in the value of 1 corresponds to a variation of the base height by 8 levels. The value 0 can not be set because of the base amount at least still the bedrock level must be generated. The default value of 8.5 corresponds to the base height of 68, which is slightly above sea level (level 63).
* Below default: The base amount is below sea level. If this is not adjusted, the area is flooded. If the value is set to "1", this corresponds to the base height 8, which is below the lava level (height 11). This lava flows from the cave openings, because all caves are automatically filled to the lava level with lava. The lava lakes, which are normally in the underground, emerge openly, because there are only a few layers underground. Rivers have dried up, when the sea level is lower. Structures are generated, they stand on pillars (villages) or float in the air (abandoned mineshafts).
* Above default: The higher the value, the longer it takes to generate the landscape. At the maximum value, the base height is 200. River valleys are deeply incised and yet dried up, because they do not reach the sea. Mountains are higher and more above the base height than normal. It is appropriate to adjust the distribution of the ore to the base height.

#### Coordinate Scale
Recommended values: 1–6000  
Default value: 684.412  
Horizontal stretch of the main world. This effectively handles "sharpness", which makes differences in the terrain more distinct. This applies to the first run of hills/mountains the game makes, but not to further changes.
* Below default: Mountains are drawn in width, their peaks and chasms disappear, they are flat although their height hardly changes. The positions of mountains and valleys remain the same.
* Above default: Mountains and hills are sharper and steeper with narrow peaks. Mountain ranges no longer exist. The valleys are covered with small hills, there are hardly any flat areas.

#### Height Scale
Recommended values: 1–6000  
Default value: 684.412  
Vertical stretch of the main world. This applies to the first run of hills/mountains the game makes, but not to further changes.
* Below default: Mountains are rounded, but only slightly lower.
* Above default: Relatively flat areas are higher and steepen, although the mountains are fairly low. If high enough (beyond the recommended values), the [Far Lands](https://minecraft.gamepedia.com/Far_Lands) appears in the sky.

#### Height Stretch
Recommended values: 0.01–50  
Default value: 12  
Everything gets stretched or crushed more along the y-axis. It pulls terrain upward.
* Below default: The lower the value, the longer it takes to generate the landscape. Lower values cause more extreme stretching, where the minimum value has the surface above level 250. It is not smooth, but still forms a flat profile. The sinks in the landscape lead into canyons of dizzying depth with giant cavities.
* Above default: All heights are upset, mountains and valleys are flat.

#### Upper Limit Scale
Recommended values: 1–5000  
Default value: 512  
Make terrain more solid/riddled with holes depending on how close the values are to the lower limit scale values. Note however, that it is used in cave/cavern generation, and so setting them far apart with caves/caverns turned off doesn't give you holed terrain.
* Below default: The lower the value, the longer it takes to generate the landscape. This raises the heights of some mountains and parts of the entire landscape sharply without changing their positions, while other parts of the landscape remain unchanged. The increase in height is nonlinear. Values close to the minimum already have an enormous impact, but the larger values have a lower the impact. At the minimum value, the surface is calculated well above the maximum height and capped at level 256. This leads to completely flat planes. There are huge cavities where the walls are not rounded, but have rather smooth, blocky edges.
* Above default: The same mountains that extend when lowering the value in the height will always flatter while raising the value, while the mountains of the other parts of the landscape remain unchanged. With the maximum value mountains are almost gone.

#### Lower Limit Scale
Recommended values: 1–5000  
Default value: 512  
Make terrain more solid/riddled with holes depending on how close the values are to the upper limit scale values. The further apart the values, the more holes there are in the landscape.{{verify}} Note however, that it is used in cave/cavern generation, and so setting them far apart with caves/caverns turned off doesn't give you holed terrain. This setting has the same effect as the Upper Limit Scale, except that it affects parts of the landscape which the Upper Limit Scale does not affect.

#### Biome Depth Weight
Recommended values: 1–20  
Default value: 1  
Changes the height of the biomes. With increasing value the heights of the biomes are increased, without affecting the rest of the landscape. A maximum setting of 20 results in cone mountains that would exceed the maximum height of 256 meters and cap there. Large valleys of normal landscape generate between the mountains. The middle screenshot shows the value of 3.

#### Biome Depth Offset
Recommended values: 0–20  
Default value: 0  
Determines the surface level of the biome. The surface level of the biome is raised, but not the height of the features of the biome (e.g. hills). For example, in a tundra biome the surface at a setting of 0 is near the ocean level as normal. When set to 2, the surface is already at 100 meters, at 5 it is 150 meters and 10 at 250 meters. A further increase of the value leads to surfaces that would exceed the maximum height of 256 meters. The landscape is then capped. Therefore, at the maximum value 20 only a smooth, green sectional area at the level of 256 is visible. If set to -3.75 through a custom preset, the would-be sea level will approximately coincide with layer 0.

#### Biome Scale Weight
Recommended values: 1–20  
Default value: 1  
Determines the weight of biome specific characteristics. With increasing values, these characteristics are weighted more heavily. At the maximum value all tundra hills are over 240 meters high.

#### Biome Scale Offset
Recommended values: 0–20  
Default value: 0  
Moves biome specific characteristics. With increasing value these characteristics are moved further. The higher the value, the longer it takes to generate the landscape. 

