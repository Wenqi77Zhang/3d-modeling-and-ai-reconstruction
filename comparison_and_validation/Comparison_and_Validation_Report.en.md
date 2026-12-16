# Christmas Snow Globe Ornament — Model Comparison and Engineering Validation

At a common height of **200 mm**, the final AI reconstruction matched the traditional model’s width to within **0.39%**. The glass opening was still **0.44 mm too narrow on each side** to pass over the snow insert.

## Modeling Methods

We compared the [traditional design](../traditional_modeling/Traditional_Modeling_Report.en.md) with two [AI reconstructions](../ai_reconstruction/AI_Reconstruction_Report.en.md) from the same image. Meshy 6 Lite provided the direct image-to-3D baseline. GPT generated the Blender script for the final model.

[![Traditional model, Meshy 6 Lite v01 and final AI model shown from the front](references/model_comparison.png)](references/model_comparison.png)

*Figure 1. Blender’s Cycles viewport shows the traditional, Meshy 6 Lite and final AI models from left to right. In [Material Preview](references/material_preview.png), reflections obscured the traditional model’s interior at the same viewing angle and lighting settings.*

| Method | Ease of use and strengths | Limitations |
| --- | --- | --- |
| Traditional modeling | Editing individual parts gave us direct control over the glass seat, six locating recesses and engraved lettering. | Shaping the nine parts and aligning their mating surfaces required the most manual work. |
| Meshy 6 Lite v01 | A single image produced a recognizable model with little setup. | Splitting the mesh yielded only four disconnected pieces. Several ornaments remained joined, making local edits difficult. |
| GPT + Blender | The script let us adjust dimensions and edit the cover independently of the ornaments. | Revising the geometry required some scripting knowledge. The lettering was a texture, and the snow insert lacked locating recesses. |

## Dimensions and Mesh Quality

We converted all OBJ coordinates to millimeters. A named object can contain several disconnected pieces, so we counted objects and connected components separately.

| Measurement | Traditional | Meshy 6 Lite v01 | Final AI |
| --- | ---: | ---: | ---: |
| Width × depth (mm) | 237.04 × 237.04 | 248.88 × 248.94 | 237.96 × 237.96 |
| Width difference | Reference | +4.99% | +0.39% |
| Named objects | 9 | 1 | 69 |
| Triangles | 3,811,340 | 380,906 | 404,392 |
| Degenerate triangles | 11 | 0 | 12,958 |
| Boundary edges | 0 | 0 | 4,849 |
| Edges counted three or more times | 0 | 0 | 13,335 |
| Connected components | 9 | 4 | 390 |
| Components with open boundaries | 0 | 0 | 228 |

A closed surface normally uses each edge twice. An edge used once marks an open boundary. Merging vertices whose coordinates matched to six decimal places in millimeters reduced the final model’s boundary count from **32,912 to 4,849**.

[![Boundary edges and edges counted at least three times by feature of the AI model](references/edge_distribution.png)](references/edge_distribution.png)

*Figure 2. Tree branches accounted for 2,366 of the 4,849 boundary edges. Numbers in parentheses give the [object count](references/object_edges.csv) for each group.*

Triangles that collapse to a line or point can repeat an edge. When we excluded triangles smaller than 10⁻⁹ mm² from the calculation, no edge occurred more than twice. **3,784 boundary edges remained.** This check left the exported mesh unchanged.

## Assembly Fit

The [traditional cover](../traditional_modeling/Traditional_Modeling_Report.en.md#assembly-and-interfaces) lowers over the snow insert and rests in a groove in the base. We checked the same sequence on the final AI model. We measured radii from the centerline and heights from the underside of the base.

[![Radial profiles of the glass rim, snow insert and base seat in the final AI model](references/cover_fit.png)](references/cover_fit.png)

*Figure 3. The narrowest part of the glass opening must pass the widest part of the snow insert as the cover descends. The two radii differ by 0.44 mm.*

| Fit check | Clearance (mm) | Interpretation |
| --- | ---: | --- |
| Cover opening over the snow insert | 101.61 − 102.05 = **−0.44** | The opening catches on the widest part of the insert as the cover descends. |
| Outer rim inside the base seat | 103.50 − 102.97 = **+0.53** | The seat has enough radial space at the measured height. |
| Bottom of the rim above the seat | 39.915 − 38.812 = **+1.103** | The glass sits above the support surface in the exported model. |

Reducing the insert radius by 0.50 mm would leave only **0.06 mm** of radial clearance before manufacturing tolerances. The seat height also needs adjustment to support the rim.

## Wall Thickness and Thin Features

We cast inward rays from up to 700 sampled faces per region, with larger faces more likely to be selected. Each ray started 0.02 mm outside the surface. The [thickness estimates](references/thickness_samples.csv) use only rays that reached another face. Meshy’s joined surfaces prevented a comparable part-by-part measurement.

[![Mean glass thickness of 2.14 and 1.38 mm, tree thickness at the tenth percentile of 1.92 and 0.72 mm, and 1.5% and 12.9% of tree readings below 1 mm](references/thickness_comparison.png)](references/thickness_comparison.png)

*Figure 4. The mean glass thickness fell by about 36% across 658 valid readings for the traditional model and 536 for the final AI model.*

The tree samples cover different regions, so the higher share of thin readings in the AI model warrants a closer check of the branch tips. The AI bunny body returned no valid readings and requires a separate section check.

## Export and Fabrication Review

Both OBJ packages reopened with the glass cover, materials and referenced textures intact. The traditional model retained nine objects and the final AI model retained 69. Both measured **200 mm** in height.

We recommend three changes before fabrication.

1. Remove collapsed triangles, repair open boundaries and repeat the edge checks.
2. Reinforce thin branches and add six locating recesses for the trees, bunny and gifts.
3. Test a glass wall closer to 2 mm, resize the insert and adjust the seat. Check the full insertion path and rim contact before making a prototype.

Physical fit remains untested.
