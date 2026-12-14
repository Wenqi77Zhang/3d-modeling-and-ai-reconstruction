# AI Reconstruction

[Project overview](../README.md) · [Technical report and workflow](AI_Reconstruction_Report.en.md) · [Traditional reference model](../traditional_modeling/README.md)

**[Download the AI OBJ package — v0.1.0 (preview)](https://github.com/Wenqi77Zhang/christmas-snow-globe/releases/download/ai-v0.1.0/SnowGlobe_AI_v0.1.0.zip)**

**Meshy 6 Lite v01** reproduces the dome, base and interior ornaments. Meshy 6 captured finer decorative details, but the existing 6 Lite export already provided a usable prototype without an additional subscription. The [technical report](AI_Reconstruction_Report.en.md) compares the generated models and documents the material adjustments.

## Opening the model

1. Extract `SnowGlobe_AI_v0.1.0.zip` and keep `SnowGlobe_AI.obj`, `SnowGlobe_AI.mtl` and `textures/` together.
2. In Blender, choose **File → Import → Wavefront (.obj)**. Use scale **1**, forward **−Z** and up **Y**.
3. Check the imported height of **200 mm**. One OBJ unit represents one metre. If your importer treats OBJ units as millimetres, apply a uniform scale of 1,000.

Blender 5.3 imported one mesh with 190,279 vertices, 380,906 triangles and both 4K maps. The base colour texture also supplies opacity. Transparency can vary between viewers. See the [rear-view inspection](AI_Reconstruction_Report.en.md#rear-view-inspection) for the glass and snow rim issues. Assembly fit and printability remain to be evaluated.

## Local Working Directories

| Directory | Contents |
| --- | --- |
| `inputs/` | Original photographs, screenshots, existing rendered images, and preprocessed image inputs |
| `raw_generations/` | Generation settings, preview evidence, and original AI outputs when downloaded |
| `working_files/` | Copies used for mesh refinement, scale alignment, and validation |
| `final_export/` | Selected model exports after validation, with matching materials and textures where applicable |
| `references/` | Selected figures that explain the input and comparison results |

Only this README, the [technical report](AI_Reconstruction_Report.en.md) and its figures are included in this directory on GitHub. The OBJ package is available through the release link above. The input collection, raw outputs, Blender scenes and working records stay local.

For the local handoff, open `final_export/meshy6lite_refined_v01/SnowGlobe_AI_Editable.blend`. Keep the original Meshy 6 Lite export in `raw_generations/meshy6lite_01/source_download/` and save further edits as separate versions.
