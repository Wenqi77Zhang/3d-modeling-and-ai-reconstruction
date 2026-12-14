# Smart Manufacturing: AI Reconstruction of a Christmas Snow Globe Ornament for 3D Printing

![Christmas snow globe ornament — traditional Blender model](traditional_modeling/references/01_Native_Blender_Render.png)

*Traditional reference model rendered directly in Blender.*

A Christmas tabletop ornament model for smart manufacturing studies in AI-assisted reconstruction, material evaluation, and 3D printing preparation. The project compares traditional Blender modeling with AI-assisted reconstruction of the same ornament, including geometry, material appearance, and manufacturability.

The traditional reference model comprises nine parts: a glass cover, an engraved wood base, a snow insert, two trees, a bunny, and three gifts. Its assembly measures approximately **237.04 × 237.04 × 200.00 mm**. It is a dry display, with no liquid-filling or sealing system.

## Models and Downloads

| Project component | Documentation | Model package |
| --- | --- | --- |
| Traditional modeling | [Overview and import instructions](traditional_modeling/README.md) · [Modeling report](traditional_modeling/Modeling_Report.en.md) | [Traditional OBJ package — v1.1.1](https://github.com/Wenqi77Zhang/christmas-snow-globe/releases/download/v1.1.1/SnowGlobe_OBJ_v1.1.1.zip) |
| AI reconstruction | [Files and export guidance](ai_reconstruction/README.md) · [Technical report](ai_reconstruction/AI_Reconstruction_Report.en.md) | [AI OBJ package — v0.1.0 (preview)](https://github.com/Wenqi77Zhang/christmas-snow-globe/releases/download/ai-v0.1.0/SnowGlobe_AI_v0.1.0.zip) |

The AI preview uses **Meshy 6 Lite v01** and retains 380,906 triangles at a height of 200 mm. The [rear-view inspection](ai_reconstruction/AI_Reconstruction_Report.en.md#rear-view-inspection) shows the remaining transparency and surface issues. Both packages open independently.

## Project Structure

The local workspace separates the traditional model from the AI reconstruction.

```text
README.md
traditional_modeling/
  README.md
  Modeling_Report.en.md
  references/                 # Four figures used by the traditional report
  SnowGlobe_Complete.obj       # Local asset; distributed through Releases
  SnowGlobe_Complete.mtl       # Local asset; distributed through Releases
  textures/                   # Local assets; distributed through Releases
ai_reconstruction/
  README.md
  AI_Reconstruction_Report.en.md
  references/                 # Images used in the AI technical report
  inputs/                     # Local reference images and input preparation
  raw_generations/            # Local, unmodified AI outputs
  working_files/              # Local refinement and validation files
  final_export/               # Local source for the AI release package
release_packages/            # Local ZIP archives for release preparation
```

A clone contains the documentation and figures. Download the model packages from the table above and extract each into its own directory.

## Asset Distribution

| Location | Contents |
| --- | --- |
| Git repository | Project READMEs, technical reports, and selected figures needed to understand the models |
| GitHub Releases | Separate traditional and AI model packages, containing final exports and required material/texture files |
| Local workspace only | Input collections, raw AI generations, editing scenes, intermediate files, logs, and release ZIPs awaiting upload |

Use the named release attachments `SnowGlobe_OBJ_v1.1.1.zip` and `SnowGlobe_AI_v0.1.0.zip`. The automatic source archives contain documentation and figures only.
