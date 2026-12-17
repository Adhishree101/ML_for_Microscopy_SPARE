# SPARE: SEM pattern and defect recovery from a single frame

**Team Krillion** · ML for Microscopy Hackathon 2026 · Challenge 1.16 (AISCIA)

Members: Adhishree Lalit, Aliza Shad, Sara Tasnim Rahman

| | Pattern 1 | Pattern 2 |
|---|---|---|
| Score (out of 100) | **100** | **80.24** |
| SPARE submission ID | **#123** | **#303** |
| Frames declared | 1 (500 V, slot 1) | 1 (1 kV, slot 7) |
| Code | [`pattern1/`](pattern1) | [`pattern2/`](pattern2) |
| Method | Physics-based model fit | Patch denoising with a noise-model correction |

![Pattern 2 result](docs/pattern2_result.png)

## Reproduce

Requires Python 3.10 or newer. Tested for both patterns with Python 3.12 and NumPy 2.5. No GPU.

1. Install: `pip install -r requirements.txt`
2. Sign in to the [challenge portal](https://challenge.aiscia.com/microscopy-hackathon-2/), download the public frames and unzip them. The frames are not redistributed here.
3. Pattern 2 (about 3 minutes):

```
python tools/make_inputs.py --download PATH_TO_PATTERN2_FRAMES --setting 1kv --slots 7 --out inputs_p2
python pattern2/run.py --inputs inputs_p2/inputs.json --output prediction_p2.zip
```

Expected defects `[x, y]`: (285, 7), (216, 55), (287, 155), (219, 202), as in [`expected/`](expected).
SHA-256 of the input file `1kv/07.npy`: `ece42e6d19c64fd05252fed4a6638826258a737ad879ccde6a9d16fdeb05dafc`

4. Pattern 1 (a few seconds):

```
python tools/make_inputs.py --download PATH_TO_PATTERN1_FRAMES --setting 500v --slots 1 --out inputs_p1
python pattern1/run.py --inputs inputs_p1/inputs.json --output prediction_p1.zip
```

Expected defect for Pattern 1: (44, 40).
SHA-256 of the input file `500v/01.npy`: `67c62af77825b4c4dad32d3c8529b4f8635e1499c65ba905ed279704a9b9d09e`

Each output zip holds `images/<field>.npy` (the reconstruction) and `submission.json` (frame count and defect points).

## Method

### Pattern 1: model fit (physics-informed)
1. Combine the declared frames, weighted by their noise.
2. Fit background, stripes and elliptical Gaussian defects by least squares.
3. Use a defect-shape and stripe prior only when a chi-square test shows the frame agrees with it.
4. If the model cannot explain a field, use a general fallback pipeline.

### Pattern 2: single-frame reconstruction
1. Run three guided block-matching filters with different patch heights and average them.
2. Invert the bias caused by clipping noisy intensities to [0, 1].
3. Smooth along the line direction where this agrees with the denoised image.
4. Keep a defect only if a dark break shows in both the input and the denoised image.

## Validation and development
See [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) for what we tried, what worked and what failed.

## How many scans informed this result
The submissions run on **one frame each**. Development used more, and we state that openly:

- Pattern 2: all 17 public 1 kV frames were used to check filters and defect detections. Slots 1, 3 and 7 were each scored on their own, along with several multi-frame sets, and settings were chosen from repeated leaderboard scores.
- Pattern 1: checks used 6 frames at 500 V and 5 at 1 kV, and the defect and stripe priors were learned from the public field.

The challenge rules count scans used for calibration or selection, so the declared count of 1 does not describe development.

## Limitations
- Settings are tuned to these patterns. We have not shown that they transfer to unseen fields.
- Pattern 1: priors come from the public field. Rotated or irregular defects are only approximated and faint ones can be missed.
- Pattern 2: assumes horizontal lines, searches only x < 440, and only finds dark breaks. Bright defects would be missed.
- Pattern 2 outputs defect points. Defect shape is carried by the reconstructed image, not by a separate mask.
- No frame alignment in Pattern 2 (the final entry uses one frame).

## Models and AI assistance
No trained neural network is used in either submitted entry. AI coding assistants were used in development: Claude (including Claude Sonnet 5.5) and, for Pattern 1, Freebuff.
