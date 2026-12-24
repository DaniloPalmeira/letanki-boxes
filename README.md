# Box Viewer

Shows the game's drop boxes in 3D. Download `letanki-boxes.zip` from the [latest release](https://github.com/DaniloPalmeira/letanki-boxes/releases/latest), extract it and open `index.html` in your browser. Nothing to install, no internet needed.

## Try a texture

Pick a box, then click **Change image** and choose an image, or paste one with Ctrl+V. The page only shows it: your files stay the same. **Original image** or F5 brings back the PNG from the folder.

The image has to follow the same layout as the PNGs in `boxes/`, with all 6 faces.

## Change a texture for good

1. Edit the box's PNG in the `boxes/` folder, keeping the file name.
2. Save it and press F5 on the page.

| Box | File |
| --- | --- |
| Repair | `boxes/repair.png` |
| Armor | `boxes/armor.png` |
| Damage | `boxes/damage.png` |
| Nitro | `boxes/nitro.png` |
| Crystals | `boxes/crystals.png` |
| Gold | `boxes/gold.png` |
| Container | `boxes/container.png` |
| Exotic Container | `boxes/exotic-container.png` |

## Check the centering

Click a face to see it straight on, then use the buttons:

- **Cross**: two lines that meet at the exact center of the face.
- **Grid**: splits the face into 8 × 8 equal parts.

## Use the texture in the game

The game uses JPG textures. Export the PNG as `box.jpg`.
