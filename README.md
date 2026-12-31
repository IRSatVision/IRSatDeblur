![IRSatDeblur — satellite shortwave infrared image deblurring. Scene 02 with synthetic severe blur on the left and the reference on the right.](preview/cover.png)

<p align="center">
  <a href="README.zh-CN.md"><b>中文说明</b></a> &nbsp; · &nbsp;
  <a href="https://huggingface.co/datasets/Why0369/IRSatDeblur"><b>Hugging Face</b></a> &nbsp; · &nbsp;
  <a href="https://pan.baidu.com/s/1QmPmqv3NMhMh-GytF36dwQ?pwd=vpit"><b>Baidu Netdisk</b></a> <code>vpit</code> &nbsp; · &nbsp;
  <a href="#download">Download</a> &nbsp; · &nbsp;
  <a href="#splits">Splits</a> &nbsp; · &nbsp;
  <a href="#data-sources">Sources</a> &nbsp; · &nbsp;
  <a href="#paper">Paper</a>
</p>

**IRSatDeblur** pairs 3,072 satellite shortwave infrared (SWIR) reference frames with 12,288 synthetically blurred images. Each frame has four blur levels, so you can compare how a model restores the same features as motion blur increases. The training, validation and test sets contain 32, 8 and 8 distinct scenes, respectively.

## Image preview

Follow the ridges in Scene 60 or the circular patterns in Scene 02 from left to right. Each row shows the same **192 × 168 pixel region** of a training frame at its original grayscale values.

![Four aligned training examples from scenes 60, 02, 14 and 57. Each reference is followed by mild, medium, heavy and severe synthetic motion blur.](preview/matrix.png)

**Try the samples offline.** Select **Code → Download ZIP** on GitHub, extract the repository and open `preview/index.html` in your browser. Drag the divider to compare the input with its reference, switch blur levels or inspect the full frame. The [sample list](preview/pairs.csv) contains 16 pairs.

<details>
<summary><b>Open the 20 original PNGs at 1024 × 1024</b></summary>

| Scene / frame | Reference | Mild | Medium | Heavy | Severe |
|:---|:---:|:---:|:---:|:---:|:---:|
| `000060_000271` | [PNG](preview/train/sharp/000060_000271.png) | [b01](preview/train/blur/000060_000271_b01.png) | [b02](preview/train/blur/000060_000271_b02.png) | [b03](preview/train/blur/000060_000271_b03.png) | [b04](preview/train/blur/000060_000271_b04.png) |
| `000002_000199` | [PNG](preview/train/sharp/000002_000199.png) | [b01](preview/train/blur/000002_000199_b01.png) | [b02](preview/train/blur/000002_000199_b02.png) | [b03](preview/train/blur/000002_000199_b03.png) | [b04](preview/train/blur/000002_000199_b04.png) |
| `000014_000239` | [PNG](preview/train/sharp/000014_000239.png) | [b01](preview/train/blur/000014_000239_b01.png) | [b02](preview/train/blur/000014_000239_b02.png) | [b03](preview/train/blur/000014_000239_b03.png) | [b04](preview/train/blur/000014_000239_b04.png) |
| `000057_000080` | [PNG](preview/train/sharp/000057_000080.png) | [b01](preview/train/blur/000057_000080_b01.png) | [b02](preview/train/blur/000057_000080_b02.png) | [b03](preview/train/blur/000057_000080_b03.png) | [b04](preview/train/blur/000057_000080_b04.png) |

</details>

## Download

**Full dataset · 5.38 GB.** Choose either mirror to download all three splits.

| Archive | Download | Extraction code | Size |
|:---|:---|:---:|---:|
| `IRSatDeblur.zip` | **[Hugging Face](https://huggingface.co/datasets/Why0369/IRSatDeblur/resolve/main/IRSatDeblur.zip?download=true)** | — | 5.38 GB |
| `IRSatDeblur.zip` | **[Baidu Netdisk](https://pan.baidu.com/s/1QmPmqv3NMhMh-GytF36dwQ?pwd=vpit)** | **`vpit`** | 5.38 GB |

The GitHub ZIP contains only the preview images, viewer, documentation, pair lists and checksum. The [Hugging Face dataset page](https://huggingface.co/datasets/Why0369/IRSatDeblur) also lists the image pairs.

1. Check the downloaded file against [SHA256SUMS](SHA256SUMS). The expected file size is **5,382,412,657 bytes**.
2. Extract the archive into an empty folder named `IRSatDeblur`. Its top-level directories are `train`, `val` and `test`.
3. Use the CSV files below to match each blurred input to its reference.

## Splits

Each scene contributes 64 reference frames. All images are 1024 × 1024, single-channel, 8-bit PNGs. We assigned entire scenes to splits before synthesizing blur. All four versions of a frame stay with their reference.

| Split and pair list | Scenes | References | Blurred images | Pairs per severity |
|:---|---:|---:|---:|---:|
| [Train](splits/train.csv) | 32 | 2,048 | 8,192 | 2,048 |
| [Validation](splits/val.csv) | 8 | 512 | 2,048 | 512 |
| [Test](splits/test.csv) | 8 | 512 | 2,048 | 512 |
| **Total** | **48** | **3,072** | **12,288** | **3,072** |

### File layout

```text
IRSatDeblur/
├── train/
│   ├── blur/
│   │   ├── 000071_000430_b01.png
│   │   ├── 000071_000430_b02.png
│   │   ├── 000071_000430_b03.png
│   │   └── 000071_000430_b04.png
│   └── sharp/
│       └── 000071_000430.png
├── val/
│   ├── blur/
│   └── sharp/
└── test/
    ├── blur/
    └── sharp/
```

The example shows one training frame. The first two fields identify the scene and frame. The suffix identifies blur severity, from `b01` (mild) through `b02` (medium) and `b03` (heavy) to `b04` (severe). All four inputs share one reference. Each CSV has two columns, `blur` and `sharp`, with paths relative to the extracted dataset root.

<details>
<summary>Read a sample or a full test pair in Python</summary>

Run from the repository root with [Pillow](https://pillow.readthedocs.io/) installed. The example reads a training sample from this repository. To use the test set, point `root` to the extracted dataset and set `manifest` to `Path("splits/test.csv")`.

```python
import csv
from pathlib import Path
from PIL import Image

root = Path("preview")
manifest = root / "pairs.csv"
with manifest.open(encoding="utf-8", newline="") as f:
    pair = next(csv.DictReader(f))

with Image.open(root / pair["blur"]) as blurred, Image.open(root / pair["sharp"]) as reference:
    assert blurred.mode == reference.mode == "L"
    assert blurred.size == reference.size == (1024, 1024)
    print(pair["blur"], "->", pair["sharp"])
```

</details>

## Data sources

1. **Satellite imagery.** The backgrounds originate from Landsat 8/9 shortwave infrared imagery. [IRSatVideo-LEO](https://github.com/XinyiYing/IRSatVideo) uses satellite backgrounds with simulated platform motion and targets to construct sequences for infrared small-target detection.
2. **Source frames.** We selected 48 scenes from the IRSatVideo-LEO component of [SatVideoIRSDT](https://github.com/TinaLRJ/SatVideoIRSDT), distributed as [Science Data Bank V2](https://www.scidb.cn/en/detail?dataSetId=66dcdb23a0fe41c4af7132b71124ab41&version=V2). We sampled frames across each sequence and used their grayscale values as references. The detection annotations are not used.
3. **Paired motion blur.** For each reference, we integrated transformed views over a simulated exposure. Translation and camera rotation make the apparent motion vary across the image. The resulting blurred inputs are synthetic. The `sharp` image is the source frame before this additional motion blur.

## Experiments

| Research question | Suggested experiment |
|:---|:---|
| Can a model restore a single blurred SWIR image? | Train on paired images, select checkpoints on the validation split and evaluate on the eight held-out test scenes. |
| How does performance change with blur strength? | Report each severity separately using the same 512 test references at every level. |
| Which structures are difficult to recover? | Compare aligned crops of the blurred input, restored image and reference. Use identical coordinates and intensity ranges across models. |
| How well does a pretrained model transfer? | Evaluate its frozen weights on the test split. Report this result separately from training or fine-tuning on IRSatDeblur. |

### Evaluation protocol

For blind evaluation, give the model **only the blurred image**. Use the reference for scoring and the severity suffix for grouping results. The image archive contains no per-image motion parameters, blur kernels or generation scripts.

For comparison with the FDGNet study, evaluate all 2,048 test pairs at full resolution. Clip and round outputs to 8-bit grayscale before scoring. Compute PSNR with a peak value of 255, SSIM with an 11 × 11 Gaussian window (σ = 1.5), and MAE on intensities scaled to [0, 1]. Average each metric over images.

## Paper

**FDGNet: Fine-detail-guided gating for blind motion deblurring of satellite shortwave infrared images**

Manuscript in preparation. The arXiv link and citation will be added here when the preprint is public.

## Attribution and use

Please acknowledge IRSatDeblur and cite the upstream resources when using this dataset.

- Li, R., Zeng, Y., Sheng, W., et al. *Infrared video satellite aerial moving target detection dataset*, V2. Science Data Bank, 2025. [Dataset DOI](https://doi.org/10.57760/sciencedb.j00240.00077) · [SatVideoIRSDT paper](https://doi.org/10.11834/jig.250536)
- Ying, X., Liu, L., Lin, Z., et al. *Infrared Small Target Detection in Satellite Videos: A New Dataset and a Novel Recurrent Feature Refinement Framework*. IEEE Transactions on Geoscience and Remote Sensing, 2025. [IRSatVideo paper](https://doi.org/10.1109/TGRS.2025.3542368)

The [source dataset record](https://api.datacite.org/dois/10.57760/sciencedb.j00240.00077) lists [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). The IRSatDeblur authors obtained separate permission to distribute the selected reference frames and their synthetically blurred counterparts. That permission does not automatically extend to further redistribution by others.
