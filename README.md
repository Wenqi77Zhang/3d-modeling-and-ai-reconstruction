# Smart Manufacturing: AI Reconstruction of a Christmas Snow Globe Ornament for 3D Printing

We built a nine-part snow globe in Blender and reconstructed it from [one product image](ai_reconstruction/references/input.png). We compared direct image-to-3D generation with a GPT-generated Blender script, then checked whether the reconstructed parts could be printed and assembled.

## Models

**[Download traditional OBJ](https://github.com/Wenqi77Zhang/3d-modeling-and-ai-reconstruction/releases/download/v2.0.0/SnowGlobe_Traditional_OBJ.zip)** · **[Download final AI OBJ](https://github.com/Wenqi77Zhang/3d-modeling-and-ai-reconstruction/releases/download/v2.0.0/SnowGlobe_AI_Final_OBJ.zip)**

[![Three OBJ models shown in the same Blender viewport](comparison_and_validation/references/model_comparison.png)](comparison_and_validation/references/model_comparison.png)

*From left to right, the [traditional model](traditional_modeling/Traditional_Modeling_Report.en.md), Meshy 6 Lite v01 and the [final AI reconstruction](ai_reconstruction/AI_Reconstruction_Report.en.md).*

## Model comparison

At a height of **200 mm**, the final AI model was **0.92 mm wider** than the traditional model. Its glass opening was **0.44 mm too narrow on each side** to pass over the snow insert.

The [model comparison and engineering validation report](comparison_and_validation/Comparison_and_Validation_Report.en.md) compares both methods with the Meshy 6 Lite baseline and identifies the changes needed for assembly and resin printing.

## Import into Blender

Each OBJ package includes the material file and its referenced textures. Keep them together when extracting the package.

1. In **Scene Properties → Units**, choose **Metric**, set the length to **Millimeters** and use **Unit Scale 1**.
2. Choose **File → Import → Wavefront (.obj)**. Set **Forward** to **−Z** and **Up** to **Y**.
3. Use the import scales below to bring both models into the same scene. Check the overall height before moving the parts.

| OBJ model | Import scale | Width × depth × height (mm) |
| --- | ---: | ---: |
| Traditional | 0.001 | 237.04 × 237.04 × 200.00 |
| Final AI | 1 | 237.96 × 237.96 × 200.00 |

### Viewing the glass cover

Set **Render Properties → Render Engine** to **Cycles**, then press **Z** and choose **Rendered**. In [Material Preview](comparison_and_validation/references/material_preview.png), reflections can hide the ornaments even with the correct [glass settings](traditional_modeling/Traditional_Modeling_Report.en.md#import-and-material-settings).

To match the comparison screenshot, open the viewport shading menu, turn off **Scene Lights** and **Scene World**, then select **Interior**. Set **Rotation** to **133°** and **Strength** to **1**.
