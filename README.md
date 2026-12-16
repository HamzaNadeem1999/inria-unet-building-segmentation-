# U-Net building segmentation on the Inria Aerial Image Labeling dataset

A U-Net with a ResNet-34 encoder for building footprint extraction from aerial imagery, evaluated under a leakage-safe spatial split. The notebook also audits where the model fails, and shows that the worst errors come from reference labels that disagree with the imagery, not from the model.

## Results

Threshold 0.40 (chosen on validation), whole 5000 x 5000 px test tiles, metrics accumulated over all pixels and objects of each test set.

| Test set | IoU | F1 | Precision | Recall | Boundary F1 | Object F1 |
|---|---|---|---|---|---|---|
| In-domain: Austin, Chicago, Kitsap, Vienna, tiles 1-5 (20 tiles) | 0.766 | 0.868 | 0.846 | 0.890 | 0.673 | 0.666 |
| Unseen city: West Tyrol (36 tiles) | 0.766 | 0.867 | 0.876 | 0.859 | 0.710 | 0.690 |

The model reaches the same IoU on a city it never saw during training or validation as on new areas of its training cities. This is a single run on one T4 GPU (about 40 minutes of training), so treat the numbers as one estimate, not a benchmark.

Pixel accuracy (0.958 in-domain, 0.985 in West Tyrol) is not used as the main metric, because most pixels are background and it is higher in Tyrol only for that reason.

![Training curves](docs/figures/training_curves.png)

![Per-tile IoU on the test tiles](docs/figures/per_tile_iou.png)

## Evaluation design

- **Spatial split.** Whole tiles are assigned to train, validation and test, so that neighbouring patches never straddle a split. A random patch split would leak.
- **Held-out city.** West Tyrol is excluded from training and validation entirely, so its score estimates transfer to a new region.
- **Whole-tile inference.** Test metrics are computed on full tiles with sliding windows, not on selected patches.

## The label audit

The three lowest-IoU patches all come from one tile (kitsap4). The reference mask shows rows of houses along new cul-de-sacs, but the photograph shows cleared, unbuilt lots. The model correctly predicts no buildings, and the labels are wrong. A single accuracy figure would have hidden this. Label noise of this kind caps the IoU any model can reach on that tile.

![Failure cases: reference labels show houses that the imagery does not](docs/figures/failure_wrong_labels.png)

![Successful extractions](docs/figures/successes.png)

## Run it

1. Download the [Inria Aerial Image Labeling dataset](https://project.inria.fr/aerialimagelabeling) (it is not included here and has its own terms of use).
2. Install the requirements: `pip install -r requirements.txt`
3. Open `notebooks/inria_unet_building_segmentation.ipynb` and point it at the data with the `INRIA_ROOT` environment variable (or `CFG["data_root"]` in the notebook). It also searches `AerialImageDataset`, `data/inria` and `/kaggle/input`.
4. Run all cells. A GPU is strongly recommended. Without the data, the notebook falls back to a small smoke test that only checks the code runs.

## Known limitations

- One training run and one seed; no confidence intervals.
- Remaining errors are mostly 1-3 px outline displacement, merged adjacent buildings, roof-like non-buildings (shipping containers, storage tanks) and the label mismatches above.
- Model weights are not included.

## Reference

Maggiori, E., Tarabalka, Y., Charpiat, G., Alliez, P. Can semantic labeling methods generalize to any city? The Inria aerial image labeling benchmark. IGARSS 2017.

## License

MIT, for the code. The dataset has its own license.
