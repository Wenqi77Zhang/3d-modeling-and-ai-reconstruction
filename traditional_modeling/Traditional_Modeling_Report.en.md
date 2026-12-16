# Christmas Snow Globe Ornament — Traditional Modeling Report

This 200 mm tabletop ornament has a glass cover, an engraved wood base and seven interior parts designed for separate resin printing. The globe contains no liquid.

## Appearance

![Christmas snow globe ornament](references/01_Native_Blender_Render.png)

*Product visualization rendered directly in Blender.*

## Geometry

Dimensions are in millimeters, listed as width × depth × height. The assembled model measures approximately **237.04 × 237.04 × 200.00 mm**.

Part names match the figure labels. OBJ object names are the exact identifiers used on import.

| Part | OBJ object | Dimensions |
| --- | --- | --- |
| Glass cover | `Glass_Cover` | 212.39 × 212.39 × 170.54 |
| Wood base | `Wood_Base` | 237.04 × 237.04 × 44.70 |
| Snow insert | `Snow_Insert` | 197.24 × 197.25 × 31.47 |
| Left tree | `Tree_Left` | 82.27 × 79.95 × 109.14 |
| Right tree | `Tree_Right` | 68.65 × 69.61 × 91.53 |
| Bunny | `Bunny` | 43.01 × 34.94 × 64.97 |
| Left gift | `Gift_Left` | 30.95 × 30.96 × 25.51 |
| Right gift | `Gift_Right` | 26.03 × 26.04 × 21.47 |
| Front gift | `Gift_Front` | 23.20 × 23.19 × 20.67 |

![Front, right, rear and top orthographic views](references/02_Orthographic_Views.png)

The four views share a 20 mm reference grid and use Blender's Z-up axes. In the vertical views, Z = 0 is the wood base underside. The dashed outline represents the hidden glass cover. Use the model coordinates and written dimensions to reproduce the assembly.

## Assembly and Interfaces

![Nine-part exploded assembly](references/03_Exploded_Assembly.png)

Print and finish the seven interior parts separately. Bond the two trees, bunny, and three gifts into the snow insert's six locating recesses. Place the snow insert on the wood base and lower the glass cover vertically into the glass seat. Preserve the OBJ's assembly positions. The exploded offsets and partial glass cover cutaway are drawing conventions only.

| Feature | Requirement |
| --- | --- |
| Glass cover | Approximate wall thickness 2.13 mm, opening diameter 198.28 mm, maximum internal width 208.12 mm |
| Glass seat | Continuous annular groove in the wood base with a 197.30 mm inner lip diameter and a 208.04 mm outer crest diameter. The rim rests 29.46 mm above the underside of the base |
| Glass opening clearance | Calculated radial clearance approximately 0.458 mm around the widest interior part |
| Snow insert perimeter | Lower edge radius 98.35 mm, maximum radius 98.65 mm. Preserve the clearance to the glass cover and the six locating recesses |
| Locating recesses | Six recesses in the snow insert with an allowance of approximately 0.20 mm per side. The smaller left tree foot has a slightly larger, unquantified gap |
| Engraving | Preserve the V-shaped *Merry Christmas* cut, maximum depth approximately 1.58 mm |

![Central section and locating interfaces](references/04_Sections_and_Interfaces.png)

Preserve the glass cover's internal cavity, the glass seat bearing surface, bow-loop openings, and integrated ornament connections. Retain the 171 spherical ornaments and 33 permanent supports. Each spiral garland has approximately 3.5 turns. Nominal wire diameters are approximately 1.18 mm on the left tree and 1.20 mm on the right tree. The seven interior parts are solid. Temporary printing supports are excluded.

## Import and Material Settings

Use the [OBJ import settings](../README.md#import-into-blender) and check that the assembly is **200 mm** high. Preserve the relative positions of all nine parts.

| Setting | Value |
| --- | --- |
| Base color | sRGB |
| Roughness and normals | Non-color data. Connect the tangent-space normal map through a Normal Map node. |
| Glass cover | Principled BSDF with transmission 1.0, refractive index 1.45 and roughness 0.035 |
| Color management | AgX, Look None, exposure 0, gamma 1 |
