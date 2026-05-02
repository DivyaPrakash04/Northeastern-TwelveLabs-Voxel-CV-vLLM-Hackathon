# Video Understanding AI — Voxel Hackathon Project

TL;DR: Detect anomalous video segments using a baseline embedding centroid, score by distance (cosine/euclid), classify suspicious segments with TwelveLabs, and review results in FiftyOne.

Contributing & License: see [CONTRIBUTING.md](CONTRIBUTING.md) and [LICENSE](LICENSE).

## Introduction

This codebase implements a video understanding pipeline focused on anomaly detection and downstream classification for triage and investigation. The system detects segments in video that deviate from a curated "baseline" of normal behaviour and then classifies those suspicious segments using TwelveLabs models. FiftyOne is used for dataset curation, visualization, and human-in-the-loop review.

## Product Design & Purpose

- Goal: provide a lightweight, auditable pipeline to automatically surface rare, safety-relevant, or suspicious events (e.g., possible crimes or incidents) from large video collections and route them for human review.
- Intended users: data scientists, ML engineers, operations teams, and incident reviewers who need to triage video at scale.
- Outcomes: ranked anomalous segments, label suggestions (categories + textual summaries), FiftyOne datasets for review, and artifacts for retraining baselines.

## High-level Architecture

- Data Ingest: raw videos (local disk, cloud object storage, or Hugging Face datasets).
- Preprocessing: frame extraction, optional upscaling and normalization (`upscale.py`).
- Embedding Extraction: compute per-segment embeddings and persist (`training_segment_embeddings.npy`).
- Baseline Modeling: compute centroid and baseline statistics from curated normal videos (`baseline_centroid.npy`, `baseline_stats.json`).
- Anomaly Scoring: score segments by distance from baseline; produce `training_segment_scores.csv`.
- Classification: call TwelveLabs inference API to get categorical labels and textual summaries for top anomalous segments (`voxel_ai_toolkit/__init__.py`).
- Curation & UI: export to FiftyOne for visualization and manual labeling (`anomaly_to_fiftyone.py`, `fiftyone_demo.py`).
- Serving & API: lightweight backend for serving results and exposing endpoints (`run_backend.py`, `voxel_ai_toolkit/backend.py`).

## Baseline Strategy

- Purpose: capture the distribution of "normal" activity for a specific camera, scene, or context so anomalies are measured relative to realistic expectations.
- Artefacts: `baseline_centroid.npy` (vector centroid), `baseline_stats.json` (distribution metrics), and `training_segment_embeddings.npy` (training embeddings).
- Curation: build the baseline from curated normal videos (ideally stratified by camera type, time-of-day, location).
- Update: baselines should be re-computed periodically as normal behavior drifts.

## Embeddings & Chunking

- Chunking: videos are segmented into fixed or variable-length time windows (e.g., N-second segments or motion-triggered segments). Each segment maps to a single embedding.
- Embedding model: the repository stores and uses embeddings (precomputed or produced by a model in your stack). Embeddings are saved as NumPy arrays (`*.npy`) for batch scoring.
- Storage: embeddings are persisted to disk and referenced by a manifest; large volumes should be stored in object storage (S3) with metadata persisted in a lightweight DB.

## Anomaly Scoring & Methods

- Distance metric: compute similarity/distance between a segment embedding and the baseline centroid.
- Common metrics: cosine similarity or Euclidean distance are supported. Cosine similarity is robust to magnitude scaling; Euclidean distance can be useful when embeddings encode absolute magnitudes.
- Scoring: higher distance (or lower cosine similarity) indicates higher anomaly score. Use percentile thresholds or `k`-top selection to choose segments for review.
- Calibration: use `baseline_stats.json` to translate raw distances into z-scores or percentiles to make thresholds comparable across cameras.

Recommendation: start with a conservative threshold such as the top 1% of anomaly scores or a z-score > 2; tune per-camera to balance false positives and detection rate.

## TwelveLabs Models & Classification

- Role: provide category labels and textual descriptions for suspicious segments (e.g., `theft`, `assault`, `vandalism`, `fire`, `crowding`).
- Integration: `voxel_ai_toolkit/__init__.py` contains helper functions to call TwelveLabs APIs; API key is read from the environment variable `TWELVELABS_API_KEY`.
- Output: model returns structured labels and free-text summaries which are attached to segment records in FiftyOne for reviewer validation.

## What the Model Helps Identify

- The pipeline highlights segments that differ from baseline normal behavior and suggests likely categories and summaries.
- Typical detections: abrupt motion patterns, objects appearing/disappearing, crowding, smoke/fire indicators, fighting or aggressive motion, abandoned items, loitering, and other unusual patterns relative to baseline.
- Note: the anomaly detector is unsupervised and flags unusualness, not guilt. Human review is required to confirm incidents and take action.

## Evaluation & Metrics

- Detection: precision@k, recall@k, and AUROC on labeled test sets.
- Classification: precision, recall, and F1 per category for TwelveLabs outputs.
- Operational: time-to-detection, false positive rate per camera, human reviewer throughput.

## Running Locally (dev quick-start)

1. Create and activate a virtual environment:
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
2. Set TwelveLabs API key (do not commit):
```powershell
setx TWELVELABS_API_KEY "<YOUR_API_KEY>"
# or create a local .env (ensure it's in .gitignore)
``` 
3. Run demo exporters and backend:
```powershell
python anomaly_to_fiftyone.py
python fiftyone_demo.py
python run_backend.py
```

## Security & Best Practices

- Never commit secrets: remove `.env` from the repo and store secrets in GitHub Actions Secrets / your secret manager.
- Add `gitleaks` scanning to CI for pull requests.
- Rotate any API keys that were previously exposed.

How to add repository secrets (GitHub UI):
1. Go to your repository → Settings → Secrets → Actions → New repository secret.
2. Name: `TWELVELABS_API_KEY`; Value: paste the key; Save.

How to add via GitHub CLI:
```powershell
echo "<YOUR_API_KEY>" | gh secret set TWELVELABS_API_KEY --repo <OWNER/REPO> --body -
```

If a key was committed previously, rotate it immediately at the provider and treat the old key as compromised.

## Detailed Examples & Snippets

### Tested environment
- Python: Tested with Python 3.10. Python 3.9+ may work but 3.10+ is recommended.
- Key packages: `fiftyone`, `numpy`, `twelvelabs` (see `requirements.txt`).
- External deps: `ffmpeg` is required for frame extraction—install via your OS package manager or download a binary and set `FFMPEG_BIN` if not on PATH.

### Quickstart (cross-platform)
Windows (PowerShell):
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
setx TWELVELABS_API_KEY "<YOUR_API_KEY>"
python run_backend.py
```
macOS / Linux:
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export TWELVELABS_API_KEY="<YOUR_API_KEY>"
python run_backend.py
```

### Example: compute centroid & score using cosine similarity (Python snippet)
```python
import numpy as np
from numpy.linalg import norm

# embeddings: shape (N, D)
embeddings = np.load('training_segment_embeddings.npy')

# baseline centroid
centroid = embeddings.mean(axis=0)

def cosine_sim(a, b):
	return np.dot(a, b) / (norm(a) * norm(b) + 1e-10)

# score each segment (1 - cosine) -> higher means more anomalous
scores = 1.0 - np.array([cosine_sim(e, centroid) for e in embeddings])

# get top-k anomalies
top_k = 10
idx = np.argsort(scores)[-top_k:][::-1]
print('Top anomalous segment indices:', idx)
```

### TwelveLabs integration example (minimal)
```python
from twelvelabs import TwelveLabs
client = TwelveLabs(api_key=os.environ.get('TWELVELABS_API_KEY'))

# send a local clip for analysis (pseudocode - see voxel_ai_toolkit/backend.py for wrapper)
res = client.analyze_file('clip.mp4', task='summarize')
print(res)
```

### Backend helper usage (Python)
Use `run_backend.py` as a simple example calling the library API:
```python
from voxel_ai_toolkit import backend
res = backend.process_video(video_path='path/to/video.mp4', output_dir='./out', api_key=os.environ['TWELVELABS_API_KEY'], segment_seconds=10, baseline_dir='path/to/baseline', top_k=3)
```

### Example: expected output (sample JSON)
This is an example of the dictionary `process_video()` returns (keys and structure may vary slightly):
```json
{
	"status": "success",
	"video": "path/to/video.mp4",
	"anomalies": [
		{"segment_id": 12, "start_s": 120, "end_s": 130, "score": 0.87, "labels": ["crowding"], "summary": "Multiple people gather quickly near doorway"},
		{"segment_id": 47, "start_s": 470, "end_s": 480, "score": 0.82, "labels": ["loitering"], "summary": "Person remains stationary for prolonged period"}
	],
	"metrics": {"n_segments": 300, "top_k": 3}
}
```

### API / Endpoints
- This repo includes `run_backend.py` as an example script and `voxel_ai_toolkit/backend.py` which exposes helper functions like `process_video()` to run the pipeline programmatically. If you want an HTTP API, containerize `run_backend.py` or implement a small FastAPI wrapper around `process_video()`.


## Next Steps & Contribution

- Add a CONTRIBUTING.md with PR checklist and secrets policy.
- Add a small architecture diagram (`docs/architecture.mmd` or PNG) and link it here.
- Add CI jobs: linting, unit tests, and gitleaks checks.

---

Architecture Diagram
--------------------
- High-level flow diagram: [docs/architecture.mmd](docs/architecture.mmd) (simple overview).
- Component-level diagram: [docs/architecture_component.mmd](docs/architecture_component.mmd) (detailed components and infra). 

Select which diagram you prefer to view first: **Simple flow** (quick overview) or **Component-level** (detailed). You can find both files in the `docs/` folder.

## Resources & Links

- Event page: https://coe.northeastern.edu/event/video-understanding-ai-hackathon-at-northeastern/#:~:text=Join%20our%20in%2Dperson%20AI%20Hackathon%20focused%20on,open%2Dsource%20ecosystem%20and%20TwelveLabs'%20models%20and%20APIs.
- Recap video: https://www.youtube.com/watch?v=mn2PB64K9MI
- LinkedIn recap post: https://www.linkedin.com/feed/update/urn:li:activity:7447772186012000256

Suggested copy for a LinkedIn post (optional):

"Hey Northeastern hackathon crew 🚀

The recap video is out! Awesome seeing everything that came together in just a day.

🎥 Watch the recap: https://www.youtube.com/watch?v=mn2PB64K9MI

🔗 LinkedIn post: https://www.linkedin.com/feed/update/urn:li:activity:7447772186012000256"

