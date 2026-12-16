# Christmas Snow Globe Ornament — AI Reconstruction Technical Report

We reconstructed a Christmas snow globe from a single product image. We first tested whether image-to-3D tools could recover the ornaments behind the glass. We then used GPT to generate a Blender script from the same image and compared both approaches with the [traditional model](../traditional_modeling/Traditional_Modeling_Report.en.md).

## AI 3D Reconstruction Workflow

We used the following workflow to select a model and assess it for assembly and 3D printing.

```mermaid
flowchart TD
    A[/"Product Reference Images"/]
    B["Define Reconstruction Objectives<br/>and Constraints"]
    C["Render and Preprocess<br/>Reference Images"]
    D["AI-Based 3D Reconstruction<br/>Image-to-Mesh or Blender Python"]
    E["Align Scale and Inspect<br/>the Cover and Interior"]
    F["Refine Geometry and Materials"]
    G{"Complete Scene and<br/>Editable Cover?"}
    H[/"Select and Export the Model<br/>OBJ, Materials and Textures"/]
    I["Compare with Traditional Modeling<br/>and Assess Manufacturability"]

    A --> B --> C --> D --> E --> F --> G
    G -->|Revise input or method| C
    G -->|Refine model| F
    G -->|Yes| H --> I
```

## Reconstruction Objectives and Constraints

### Objective

Reconstruct the snow globe's appearance from 2D reference images and assess the reconstructed model's manufacturability.

### Constraints

| Aspect | Requirement |
| --- | --- |
| Input source | Use 2D images, including screenshots captured from a model viewer. Traditional model geometry, topology, and parameters are not accessed during image preparation or AI generation. |
| Appearance | Keep the glass cover, wood base, snow insert, two trees, bunny, and three gifts recognizable, with comparable layout and proportions. Interior objects must have actual 3D geometry. |
| Scale | Uniformly scale the comparison model to a height of 200 mm. |
| Output | Provide an editable mesh exported as OBJ, with its referenced material and texture files where used. |
| Refinement scope | Correct major appearance defects. Minor variations in decoration, lettering and texture are acceptable. Record any missing cavities, locating recesses or separable parts. |
| Manufacturability | Inspect cavities, openings, thin features, and unintended connections. Document defects, manufacturing implications, improvements, and remaining limitations. |

## Reference Image Rendering and Preprocessing

An existing [product render](../traditional_modeling/references/01_Native_Blender_Render.png) was retouched using OpenAI's built-in image-generation tool to prepare a [single-image input](references/input.png) for Meshy 6 Lite. The prompt requested a light gray background, reduced glass reflections, and more even illumination while preserving the main object layout.

<details>
<summary>Exact image-editing prompt</summary>

```text
Use case: lighting-weather.
Asset type: single-image input for an academic image-to-3D reconstruction project.
Input image 1 is the EDIT TARGET, an existing rendered product image. Perform a conservative image-only retouch of this exact image.

Primary request: replace the dark backdrop with a plain light neutral gray backdrop and reduce the broad bright window-like reflections and distracting glare on the glass, so the existing interior is easier to see. Keep a clear, continuous glass dome silhouette, its rim and subtle edge highlights. Use soft, even illumination. Preserve the source's square composition, viewpoint, perspective, product silhouette, relative proportions and object positions. Keep the full dome and entire wood base within the frame.

Invariants: the same tall green Christmas tree on the left and shorter green Christmas tree on the right, both with gold stars and gold decorations; the same white bunny in the middle with two upright ears, red hat and red scarf; exactly the same three gift boxes in the same places (pink-red gift with pale bow at left, small red gift with gold bow at front right, green gift with red bow behind it); the existing white snow platform and small snowballs; the same brown wooden pedestal and curved engraved words "Merry Christmas". Keep the bunny's face, pose, hat, ears, bow shapes, tree shapes, snow profile and base proportions faithful to the source. Preserve visible material colors and patterns.

Change only the background and lighting/reflection appearance as needed for clarity. This is not a redesign or a new camera view. Do not invent hidden back-side geometry, add or remove parts, rearrange objects, flatten the glass into an opaque shell, remove the glass cover, replace the bunny with a snowman, or add captions, labels, borders or a watermark.
```

</details>

| Original image · 1400 × 1400 | Processed image · 1254 × 1254 |
| :---: | :---: |
| [![Original snow globe render](../traditional_modeling/references/01_Native_Blender_Render.png)](../traditional_modeling/references/01_Native_Blender_Render.png) | [![AI-retouched reconstruction input](references/input.png)](references/input.png) |

*Figure 1. Reference image before and after 2D retouching.*

The lighter background and reduced glare make the ornaments easier to see. The layout is unchanged, but the retouching altered several details.

| Area | Observed change |
| --- | --- |
| Bunny and snow | The bunny and three snowballs appear smoother and rounder. The snow insert's faceted front edge becomes a smoother, wavy outline. |
| Tree decorations | Leaf edges and gold garland on the left tree are redrawn in the former reflection band. Stars and beads appear sharper. Details previously obscured by glare include AI estimates. |
| Gift details | The left gift's bow has rounder loops and reshaped ribbon ends. Diamond, stripe, and spot patterns on the three gifts are locally redrawn. |
| Wooden base | Wood grain and engraved strokes gain definition and contrast. The wording “Merry Christmas” is retained. |

## Model Generation and Reconstruction Adjustments

The [same cover-on image](references/input.png) was used to compare how each model represented the scene behind the glass. A convincing front view can come from a painted image, a raised pattern on the dome or a group of objects inside it. To distinguish these results, we turned off the textures, rotated each Meshy model and moved the camera inside the cover.

### Meshy — cover-on input

#### Meshy 6 Lite and Meshy 6

Meshy 6 Lite generated a **380,906-triangle** mesh. We applied **Meshy 7** to this existing mesh to generate 2K textures and physically based rendering (PBR) maps. The triangle count remained unchanged. Meshy 6 generated **957,086 triangles** from the same image, with automatic 2K texturing by Meshy 7.

| Meshy 6 Lite | Meshy 6 |
| :---: | :---: |
| [![Solid view of the Meshy 6 Lite dome and base](references/meshy6lite_solid.png)](references/meshy6lite_solid.png) | [![Solid view of the Meshy 6 dome and base](references/meshy6_solid.png)](references/meshy6_solid.png) |
| [![Meshy 7 textures on the existing 6 Lite geometry](references/meshy6lite_texture.png)](references/meshy6lite_texture.png) | [![Automatic textures on Meshy 6 with lettering on the base](references/meshy6_texture.png)](references/meshy6_texture.png) |

*Figure 2. The upper row shows the meshes with textures hidden. The lower row shows each model with Meshy 7 textures enabled.*

Both domes appeared opaque in solid view. Automatic texturing repeated the bunny and tree images across the glass. Meshy 6 reproduced the wood grain and “Merry Christmas” lettering more clearly, but the dome still obscured the interior.

#### Interior geometry

With textures hidden and the camera inside each dome, we could see the bunny, two trees, gifts and snowballs as three-dimensional forms. The 6 Lite mesh had retained these shapes even though the textured exterior concealed them.

| Meshy 6 Lite | Meshy 6 |
| :---: | :---: |
| [![6 Lite bunny with a shallow hat brim](references/meshy6lite_bunny.png)](references/meshy6lite_bunny.png) | [![Meshy 6 bunny with a rounded brim and distinct pompom](references/meshy6_bunny.png)](references/meshy6_bunny.png) |
| [![6 Lite star with rounded points](references/meshy6lite_star.png)](references/meshy6lite_star.png) | [![Meshy 6 star, garland and distinct beads](references/meshy6_star.png)](references/meshy6_star.png) |
| [![6 Lite gift with the left bow loop filled in](references/meshy6lite_bow.png)](references/meshy6lite_bow.png) | [![Meshy 6 gift with open loops and a distinct ribbon tail](references/meshy6_bow.png)](references/meshy6_bow.png) |

*Figure 3. Solid views inside the covers. The rows show the bunny, the right treetop and the front-right gift.*

Meshy 6 reproduced finer details. The hat brim was rounder, the star points were sharper and the tree decorations were more distinct. The difference was most visible on the gift bow. Meshy 6 preserved both openings, while the left loop merged into the ribbon on 6 Lite.

#### Meshy 7.5

Meshy 7.5 generated **1,814,272 triangles** in High Detail mode at Standard resolution, with automatic 2K Meshy 7 textures. The textured front view looked more convincing than the 6 Lite preview, particularly around the gifts and the base lettering.

| Textured front view | Oblique view with textures hidden |
| :---: | :---: |
| [![Meshy 7.5 with an apparently complete scene](references/meshy75_repeat_texture.png)](references/meshy75_repeat_texture.png) | [![Bunny and partial branches raised on the dome surface](references/meshy75_repeat_solid.png)](references/meshy75_repeat_solid.png) |

*Figure 4. With textures hidden, the bunny and lower branches appear as shallow relief on the front of the dome.*

[![Recessed impressions on the reverse of the front surface](references/meshy75_repeat_inside.png)](references/meshy75_repeat_inside.png)

*Figure 5. Looking back at the front of the dome from inside. The bunny and branches leave recessed outlines above the reversed base lettering.*

Some gifts projected from the snow, but the bunny and trees were part of the dome surface. The ears and star-topped branches visible in the texture lacked complete three-dimensional shapes.

### Tripo — cover-on input

#### Tripo H2.5

The cover-on input used triangular topology, a 2,000,000-face limit, and 4K textures, with image enhancement, PBR, and part generation disabled. The result contained **502,094 faces**.

[![Tripo H2.5 result](references/tripo_h25_preview.png)](references/tripo_h25_preview.png)

*Figure 6. Tripo H2.5 reconstructs the interior group but lacks the complete cover and wood base.*

Extra rings and thin sheets distort the snow insert.

#### Tripo H3.5 Preview

H3.5 Preview used the same cover-on image and shared settings as H2.5, with Ultra geometry disabled. The result contained **1,986,326 faces**.

[![Tripo H3.5 with an opaque open-front cover](references/tripo_h35_preview.png)](references/tripo_h35_preview.png)

*Figure 7. Tripo H3.5 preserves the base and interior more fully, but the cover is opaque and open at the front.*

### Revising the input to expose the ornaments

Neither platform produced a transparent cover with a clearly visible interior. We therefore placed the dome beside the assembly in a [revised reference image](references/cover_detached.png) so the ornaments could be seen directly.

#### Tripo H3.5 Ultra — detached-cover input

[![Revised reference showing the detached cover beside the assembly](references/cover_detached.png)](references/cover_detached.png)

*Figure 8. The revised input places the glass cover beside the assembly.*

The Ultra model contained **5,375,070 faces**. The star points and “Merry Christmas” lettering were visible even with textures hidden.

[![Tripo H3.5 Ultra uncovered assembly](references/tripo_h35_ultra_solid.png)](references/tripo_h35_ultra_solid.png)

*Figure 9. Tripo H3.5 Ultra retains detailed ornaments and visible lettering but lacks the glass cover.*

Adding the missing cover would require further modeling. The visual improvement over 6 Lite was too small to justify the H3.5 export fee.

## Preliminary Selection and Alternatives

| Candidate | Main finding | Decision |
| --- | --- | --- |
| **Meshy 6 Lite** | The dome, base and main interior forms were present. Some small details merged. | **Initial prototype** |
| Meshy 6 | More distinct ornaments and lettering. Export required a Pro subscription. | Higher-detail comparison |
| Meshy 7.5 | Convincing front view, but the bunny and trees formed a relief on the dome. | Excluded |
| Tripo H2.5 | Incomplete cover and base, distorted snow insert. | Excluded |
| Tripo H3.5 Preview | Opaque shell with an open front. | Excluded |
| Tripo H3.5 Ultra | Missing cover and limited visual gain for the export cost. | Excluded |

### Meshy 6 Lite v01 as the baseline

Meshy 6 resolved finer details, but 6 Lite captured the cover and ornaments at no additional export cost. For the first prototype, we adjusted the glass material and applied the wood grain and lettering from the [original render](../traditional_modeling/references/01_Native_Blender_Render.png). We kept all 380,906 triangles and their connections intact.

| Front view | Oblique view |
| :---: | :---: |
| [![Front of the locally refined 6 Lite v01 model in Meshy](references/meshy6lite_reuploaded_preview.png)](references/meshy6lite_reuploaded_preview.png) | [![Oblique view of 6 Lite v01 showing visibility problems near the base](references/meshy6lite_selected_oblique.png)](references/meshy6lite_selected_oblique.png) |

*Figure 10. Meshy 6 Lite v01 after material adjustments. The ornaments are visible from the front, but the snow rim appears uneven at an angle.*

## Further Reconstruction and Refinement

We scaled all four reconstructions from the [same image](references/input.png) to **200 mm** in height. The traditional model was **237.04 mm** wide.

| Measure | Meshy 6 Lite v01 | Hunyuan3D<br>2.1 Shape | Hunyuan3D<br>Studio V3.6 | GPT + Blender |
| --- | :---: | :---: | :---: | :---: |
| Front view | [<img src="references/meshy6lite_front.png" alt="Meshy 6 Lite with the ornaments visible through the dome" width="152">](references/meshy6lite_front.png) | [<img src="references/hunyuan_shape.png" alt="Hunyuan3D Shape with a plain cover and base" width="152">](references/hunyuan_shape.png) | [<img src="references/hunyuan_studio.png" alt="Hunyuan3D Studio with the front of the dome missing" width="152">](references/hunyuan_studio.png) | [<img src="references/gpt_front.png" alt="GPT and Blender reconstruction with the cover in place" width="152">](references/gpt_front.png) |
| Width × depth<br>(mm) | 248.88 × 248.94 | 243.66 × 243.42 | 252.81 × 253.04 | 237.96 × 237.96 |
| Width difference | +4.99% | +2.79% | +6.65% | **+0.39%** |
| Triangles | 380,906 | 553,052 | 488,080 | 404,392 |
| Mesh objects | 1 | 1 | 1 | **69** |
| Cover and<br>interior | Both present,<br>parts joined | Outer shell only | Interior present,<br>cover incomplete | Full cover,<br>separately editable |

*Figure 11. We opened the Meshy and GPT + Blender OBJs in Blender for the two outer screenshots. The middle columns show the original Hunyuan3D exports.*

## Final Model Selection

We selected **GPT + Blender**. Its width was within **0.39%** of the traditional model, and we could adjust the glass independently of the snow and wood.

| Assembled model | Cover hidden |
| :---: | :---: |
| [![Final reconstruction with the transparent cover in place](references/gpt_assembled.png)](references/gpt_assembled.png) | [![Interior view of the selected model](references/gpt_interior.png)](references/gpt_interior.png) |

*Figure 12. The final OBJ in Blender’s Cycles viewport. Hiding only the cover reduced the visible object count from 69 to 68. The viewpoint stayed fixed.*

The [model comparison and engineering validation report](../comparison_and_validation/Comparison_and_Validation_Report.en.md) examines mesh quality and assembly fit.
