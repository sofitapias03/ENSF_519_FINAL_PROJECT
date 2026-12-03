# ENSF 519 Final Project – Garbage Classification

## Project Setup

### 1. Create a virtual environment

```bash
python -m venv .venv
```

### 2. Activate the virtual environment

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

The Garbage Classification V2 dataset will be downloaded using KaggleHub and stored in a local cache. If the dataset has already been downloaded, the cached version will be reused.

### 4. Run the notebook

1. Open `notebooks/scratch_cnn.ipynb` or `notebooks/resnet_adaption.ipynb`  in VS Code.
2. Click **Select Kernel** in the top-right corner.
3. Select the `.venv` Python environment.
4. Run the notebook cells.

## AI Use Statement

Generative AI tools were used to support project development by providing
implementation suggestions, assisting with debugging and troubleshooting,
and improving documentation. All AI-generated suggestions were reviewed
by team members for accuracy, relevance, and suitability before being
incorporated into the project. 