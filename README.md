<img src="docs/mineshader.svg" width="100%" alt="MineShader Enhancer · Subsurface controls for Blender" />

**English** · [Türkçe](README.tr.md) &nbsp; / &nbsp; [Download Python file](https://github.com/barismsi/MineShader-Enhancer/raw/refs/heads/main/MineShader%20Enhancer.py) &nbsp; · &nbsp; [Source](MineShader%20Enhancer.py)

Adjust subsurface scattering across Minecraft materials from one Blender panel. MineShader edits **Principled BSDF** nodes. The texture images on disk stay unchanged.

> [!IMPORTANT]
> Save a copy first. **Apply Texture Settings** marks materials on the selected meshes. It then updates **every** matching material in the file, including materials on unselected objects. Moving a slider repeats the file-wide update.

## Comparison

| Weight 0 | Weight 1 |
| :---: | :---: |
| ![Opaque robot shells](docs/opaque.jpg) | ![Softer highlights on the same three shells](docs/scatter.jpg) |

The three painted shells share a radius of 0.5 on each axis for the second render, with Scale set to 0.65. The camera and lights stayed fixed. Both images were rendered in Cycles using Blender 5.2.2 LTS.

**Version 0.1.1** looks up shader inputs by name. Earlier versions used numeric positions that changed in Blender 5.2.2.

## Install

1. [Save the Python file](https://github.com/barismsi/MineShader-Enhancer/raw/refs/heads/main/MineShader%20Enhancer.py) as `MineShader Enhancer.py`. If your browser opens the source, use **Save As** and keep the `.py` extension.
2. Open **Edit → Preferences → Add-ons → Install from Disk** and choose that file.
3. Enable **MineShader Minecraft Texture Editor**.
4. In the 3D Viewport, press **N** and open **MineShader**.

## Try a small scene

1. Give a mesh a material with a Principled BSDF node. Start with an unlinked subsurface input.
2. Select the mesh and click **Apply Texture Settings**. A material named `Stone` becomes `Minecraft_Stone`.
3. Change **Weight** while previewing in Cycles. Compare the result with Weight at zero, then tune Radius and Scale.

| Control | Default | Range | Purpose |
| --- | ---: | ---: | --- |
| Weight | 1.0 | 0–1 | Amount of subsurface scattering |
| Radius X / Y / Z | 0.5 each | 0–100 | Scattering distance for the red, green and blue channels |
| Scale | 0.31 | 0–10 | Multiplier for all three distances |

## Which materials change?

- The operator checks material slots on selected **meshes**. Names already containing `minecraft` in any capitalization keep their current names.
- The update scans all node materials whose names contain `minecraft`. It adjusts top-level Principled BSDF nodes.
- A shared material affects every object using it. Linked inputs take their values from the connected node. Shaders nested inside node groups are outside the scan.

[Report an issue](https://github.com/barismsi/MineShader-Enhancer/issues) &nbsp; · &nbsp; [More projects](https://github.com/barismsi)
