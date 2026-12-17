# Smart Manufacturing: AI Reconstruction of a Christmas Snow Globe Ornament for 3D Printing

We designed a **200 mm Christmas snow globe** in Blender, then tested how well Meshy and Tripo could reconstruct it from a single image. The main challenge was to tell whether the bunny and trees were three-dimensional objects inside the globe or images on the glass.

## Reports and OBJ downloads

| Technical report | Focus | Model downloads |
| --- | --- | --- |
| [**Traditional modeling**](traditional_modeling/Traditional_Modeling_Report.en.md) | Parts and assembly | [Traditional OBJ · 136 MB](https://github.com/Wenqi77Zhang/3d-modeling-and-ai-reconstruction/releases/download/v2.0.0/SnowGlobe_Traditional_OBJ.zip) |
| [**AI reconstruction**](ai_reconstruction/AI_Reconstruction_Report.en.md) | Platform trials and selection | [Final AI OBJ · 8.9 MB](https://github.com/Wenqi77Zhang/3d-modeling-and-ai-reconstruction/releases/download/v2.0.0/SnowGlobe_AI_Final_OBJ.zip) |
| [**Comparison and validation**](comparison_and_validation/Comparison_and_Validation_Report.en.md) | Fit and printability | [Both packages · v2.0.0](https://github.com/Wenqi77Zhang/3d-modeling-and-ai-reconstruction/releases/tag/v2.0.0) |

For Blender, download either OBJ package. Each ZIP includes the mesh, its MTL material file and textures. GitHub’s **Source code** archives contain the reports, figures and data separately.

## Traditional modeling in Blender

We built the globe as **nine separate parts**. The glass cover rests on an engraved wooden base. We designed the seven interior pieces for separate resin printing, with six recesses in the snow insert to hold the two trees, the bunny and three gifts.

| Assembled globe | Exploded assembly |
| :---: | :---: |
| [![Traditional snow globe rendered in Blender](traditional_modeling/references/01_Native_Blender_Render.png)](traditional_modeling/references/01_Native_Blender_Render.png) | [![Exploded view of the cover, six ornaments, snow insert and base](traditional_modeling/references/03_Exploded_Assembly.png)](traditional_modeling/references/03_Exploded_Assembly.png) |

The cover has to clear the snow insert before its rim reaches the circular groove in the base. We left about **0.46 mm of clearance per side** at the widest point. The [section drawings](traditional_modeling/references/04_Sections_and_Interfaces.png) show how the rim sits in the groove and where each ornament fits.

We documented the proportions in [four orthographic views](traditional_modeling/references/02_Orthographic_Views.png). For the AI comparison, we chose two details that are easy to inspect from several angles. The gift bows have open loops, and the *Merry Christmas* engraving cuts approximately 1.58 mm into the wood at its deepest point.

## Reconstructing the ornaments behind the glass

We reduced glare in the Blender render and replaced the dark background with light gray. We tested five Meshy and Tripo configurations with the [same image of the assembled globe](ai_reconstruction/references/input.png). We kept the original geometry and dimensions out of the AI inputs.

### Checking the interior

We used **Meshy 6 Lite** to generate the geometry and **Meshy 7** to texture that same mesh. The automatic texture repeated the bunny and trees on the glass. When we hid the texture and moved the camera inside the dome, we could see the bunny’s face, hat and scarf as three-dimensional forms.

| Automatic texture on the dome | Inside the same dome with textures hidden |
| :---: | :---: |
| [![Bunny and trees repeated on the surface of the Meshy 6 Lite dome](ai_reconstruction/references/meshy6lite_texture.png)](ai_reconstruction/references/meshy6lite_texture.png) | [![Close view of the modeled bunny and branches inside the Meshy 6 Lite dome](ai_reconstruction/references/meshy6lite_bunny.png)](ai_reconstruction/references/meshy6lite_bunny.png) |

### Comparing Meshy and Tripo

| Model | What the inspection showed |
| --- | --- |
| Meshy 6 Lite | The cover, base and ornaments were present. [One bow loop](ai_reconstruction/references/meshy6lite_bow.png) had filled in. |
| Meshy 6 | Both [bow loops](ai_reconstruction/references/meshy6_bow.png) remained open and the star points were sharper. Export required a Pro subscription. |
| Meshy 7.5 | The [textured view](ai_reconstruction/references/meshy75_repeat_texture.png) looked complete. The [solid view](ai_reconstruction/references/meshy75_repeat_solid.png) showed the bunny and branches as shallow relief on the dome. |
| Tripo H2.5 | The [interior](ai_reconstruction/references/tripo_h25_preview.png) was recognizable, but the cover and wooden base were incomplete. |
| Tripo H3.5 Preview | The base and ornaments were clearer. The [opaque cover](ai_reconstruction/references/tripo_h35_preview.png) was open at the front. |

To expose the ornaments, we [placed the cover beside the globe](ai_reconstruction/references/cover_detached.png) in a revised input. [Tripo H3.5 Ultra](ai_reconstruction/references/tripo_h35_ultra_solid.png) recovered sharp stars and legible lettering but omitted the cover. The gain in detail was too small to justify the export fee and the work of rebuilding the glass.

### Choosing the first prototype

We chose **Meshy 6 Lite** as the baseline because it captured the cover and the interior at no extra export cost. We adjusted the glass material and applied wood grain and lettering from the original render. The [refined prototype](ai_reconstruction/AI_Reconstruction_Report.en.md#meshy-6-lite-v01-as-the-baseline) retained all **380,906 triangles**. The cover and ornaments still shared one mesh object, making it difficult to edit the glass independently.

## Final selection and engineering checks

We [compared the prototype](ai_reconstruction/AI_Reconstruction_Report.en.md#further-reconstruction-and-refinement) with two Hunyuan3D models and a reconstruction built from a GPT-generated Blender script. **GPT + Blender** came closest to the reference width and let us [hide or adjust the cover](ai_reconstruction/AI_Reconstruction_Report.en.md#final-model-selection) without changing the ornaments.

[![Traditional, Meshy 6 Lite and final AI models in the same Blender viewport](comparison_and_validation/references/model_comparison.png)](comparison_and_validation/references/model_comparison.png)

*From left to right, the traditional model, Meshy 6 Lite and GPT + Blender, each scaled to 200 mm in height.*

The final AI model was **0.92 mm (0.39%) wider** than the traditional model. Its [cover opening](comparison_and_validation/Comparison_and_Validation_Report.en.md#assembly-fit) was **0.44 mm too narrow per side** to pass over the insert. We also found [open mesh edges](comparison_and_validation/Comparison_and_Validation_Report.en.md#dimensions-and-mesh-quality) and [thin branches](comparison_and_validation/Comparison_and_Validation_Report.en.md#wall-thickness-and-thin-features). Physical fit remains untested.

## Import into Blender

1. Extract each package separately. Keep the OBJ, material file and textures together.
2. In **Scene Properties → Units**, choose **Metric** and **Millimeters** with **Unit Scale 1**.
3. Choose **File → Import → Wavefront (.obj)**. Set **Forward** to **−Z**, **Up** to **Y** and the scale as shown below.

| Model | Import scale | Expected width × depth × height |
| --- | ---: | ---: |
| Traditional | 0.001 | 237.04 × 237.04 × 200.00 mm |
| Final AI | 1 | 237.96 × 237.96 × 200.00 mm |

### Viewing the glass cover

Set **Render Properties → Render Engine** to **Cycles**, then press **Z** and choose **Rendered**. In [Material Preview](comparison_and_validation/references/material_preview.png), reflections can hide the ornaments even with the correct [glass settings](traditional_modeling/Traditional_Modeling_Report.en.md#import-and-material-settings).

To match the comparison screenshot, open the viewport shading menu, turn off **Scene Lights** and **Scene World**, then select **Interior**. Set **Rotation** to **133°** and **Strength** to **1**.
