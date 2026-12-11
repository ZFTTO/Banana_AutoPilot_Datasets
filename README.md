# 🍌 Banana AutoPilot Datasets

Driving datasets for the [Banana AutoPilot](https://github.com/ZFTTO/Banana_AutoPilot) project, containing camera images and human steering/throttle commands for CNN-based behavior cloning.

## 1. Download Dataset

**Latest Release: v1.0.0**

- **File:** `datasets.zip`
- **Size:** ~1.4 GB
- **Format:** ZIP

**[Download Dataset (v1.0.0)](https://github.com/ZFTTO/Banana_AutoPilot_Datasets/releases/download/v1.0.0/datasets.zip)**

[View All Releases](https://github.com/ZFTTO/Banana_AutoPilot_Datasets/releases)

> The dataset is distributed through GitHub Releases to keep the repository lightweight. You do not need to clone this repository to download the data.

## 2. Dataset Structure

Banana AutoPilot uses the following dataset format:

```text
datasets/
├── session_001/
│   ├── images/
│   │   ├── 000001.jpg
│   │   ├── 000002.jpg
│   │   └── ...
│   ├── labels.csv
│   └── metadata.json
├── session_002/
│   └── ...
└── ...
```

Each session contains:

| File | Description |
|---|---|
| `images/` | Camera images recorded during driving |
| `labels.csv` | Corresponding throttle and steering commands |
| `metadata.json` | Recording information and camera settings |

Each image is paired with a human driving command, allowing a CNN to learn how to imitate human driving behavior.

## 3. How to Use

### Step 1 — Download

Download `datasets.zip` from the latest GitHub Release.

### Step 2 — Extract

Extract the ZIP into your local [Banana AutoPilot](https://github.com/ZFTTO/Banana_AutoPilot) project.

Ensure that the final structure looks like:

```text
Banana_AutoPilot/
├── datasets/
│   ├── session_001/
│   ├── session_002/
│   └── ...
├── bc/
├── workflows/
└── ...
```

### Step 3 — Train Your CNN

**Option A: Google Colab (Recommended)**

Upload `datasets.zip` to your Google Drive:

```text
MyDrive/
└── Banana_AutoPilot_Data/
    └── datasets.zip
```

Then open the [Behavior Cloning Tutorial in Google Colab](https://colab.research.google.com/github/ZFTTO/Banana_AutoPilot/blob/main/notebooks/behavior_cloning_tutorial.ipynb).

**Option B: Local Training**

From the Banana AutoPilot project directory:

```bash
uv run python -m bc.training \
  --dataset-directory datasets \
  --output-directory models/banana_bc_v1
```

## 4. Related Projects

- [Banana AutoPilot](https://github.com/ZFTTO/Banana_AutoPilot) — CNN training, data collection, and autonomous driving.
- [Banana Car](https://github.com/ZFTTO/Banana_Car) — ESP32-S3 firmware and vehicle control.

## 5. Notes

- Dataset quality depends on the recorded driving demonstrations.
- Ensure training data contains meaningful throttle and steering variations.
- GitHub Releases are used to distribute large dataset archives.
- Data may be updated or expanded in future releases.
