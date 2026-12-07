# KCAD-MV: A Multi-view Dataset of Korean Cultural Artifacts

KCAD-MV (Korean Cultural Artifact Dataset, Multi-View) is a multi-view image dataset of 18 replicas of Korean cultural artifacts. All artifacts were captured with one acquisition system and one protocol: the camera and a uniform black backdrop orbit the artifact on a rotating arm, and the artifact itself stays still. Each capture covers a full 360° orbit at 3,840 × 2,160 pixels.

- 18 artifacts in five material categories: metal, wood, stone, ceramic, and fish skin
- 4,488 curated 4K images (154 to 430 per artifact)
- Structure-from-Motion camera poses (COLMAP) for every artifact
- Standard novel-view-synthesis split: every eighth image (indices 0, 8, 16, …, sorted by file name) is a test view, and the rest are training views

## Artifacts

| ID | Artifact | Material | Images |
|---|---|---|---:|
| 01 | Bronze mirror | Metal | 372 |
| 02 | Water dropper | Stone | 261 |
| 03 | Fishskin case | Fish skin | 266 |
| 04 | Glasses mold | Wood | 240 |
| 05 | Compass | Wood | 214 |
| 06 | Godrae weight | Stone | 169 |
| 07 | Oil bottle | Ceramic | 250 |
| 08 | Ritual vessel | Stone | 157 |
| 09 | Trembling hairpin | Metal | 244 |
| 10 | Seal stamp | Metal | 170 |
| 11 | Flint pouch | Metal | 336 |
| 12 | Needle case | Wood | 185 |
| 13 | Horse tally | Metal | 154 |
| 14 | Metal type | Metal | 155 |
| 15 | Fish-type clasp | Metal | 338 |
| 16 | Locker-type clasp | Metal | 430 |
| 17 | Amulet plaque | Wood | 380 |
| 18 | Gold-repaired cup | Ceramic | 167 |
| | **Total** | | **4,488** |

## Download

The data are distributed as one archive per artifact in the [Releases](../../releases) of this repository.

## Directory layout

```
<ID>_<artifact>/
├── images/          curated 4K frames (JPEG)
└── sparse/0/        COLMAP model: cameras.bin, images.bin, points3D.bin
```

The layout follows the COLMAP format used by 3D Gaussian Splatting, so each artifact folder can be passed directly as the source path (`-s`) with `--eval` to reproduce the train/test split.

## License

The dataset is released under the [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/) license. See [LICENSE](LICENSE).

## Citation

```
C. S. Kim, H. J. Kim, and H. G. Kim, "KCAD-MV: A multi-view dataset of Korean cultural artifacts,"
TechArt: Journal of Arts and Imaging Science, (under review).
```
