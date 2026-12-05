# Bordexa ✏️ → 🔌

**From hand-drawn sketch to a routed PCB with Gerber files.**

Bordexa takes a phone photo of a circuit drawn on paper and returns a KiCad schematic, a routed PCB and the Gerber + drill files a manufacturer needs. It detects the components with a YOLO26 model, rebuilds the wiring as a circuit graph, checks it for electrical mistakes, lets you correct values and polarity in a review step, and exports the board.

Graduation project — Digital Egypt Pioneers Initiative (DEPI) Round 5, Machine Learning track.

---

## Pipeline

```mermaid
flowchart LR
 A[Photo of sketch] --> B[Detect components<br/>YOLO26 · 17 classes]
 B --> C[Topology & nets<br/>OpenCV · NetworkX]
 C --> D[Validate<br/>rules + PySpice]
 D --> R[Review UI<br/>values · polarity · not a part]
 R --> E[KiCad schematic<br/>kiutils]
 R --> F[PCB · Freerouting<br/>Gerber + drill zip]
 R -. corrections .-> G[(Correction log)] -.-> H[Retraining]
```

| Stage | What it does |
|---|---|
| Detect | YOLO26s (`v1clean`) finds 17 component classes. Trained at 640 px, run at **imgsz 1024, conf 0.25**. |
| Topology | Removes paper lines and clutter, erases component boxes, traces the remaining wires, finds each part's terminals and builds nets (all grounds → one GND net). |
| Validate | Open pins, shorts, floating nets, low-confidence parts, overlapping boxes; PySpice value checks with E12/E24 suggestions. |
| Review | The web page lists every part: change the class, type a value, set pin roles (diode/LED/battery polarity, transistor E/B/C) or mark a false detection. Edits are applied to the original topology, so they never stack. |
| Export | `.kicad_sch` schematic; footprints, placement and auto-routing with Freerouting; Gerber (RS-274X) + Excellon drill + `board.kicad_pcb` in one zip. |
| Learn | User corrections are logged and designed to feed scheduled retraining (cloud path). |

## Results

| Metric | Value |
|---|---|
| Component classes | 17 |
| Test mAP50 / mAP50-95 — printed schematics | **0.887** / 0.587 |
| Test mAP50 / mAP50-95 — hand-drawn | **0.829** / 0.614 |
| Cloud vs local inference | identical detections |

Weaker classes on real phone photos: zener, LED, MOSFET, inductor, potentiometer, switch. Splits were checked for leakage with a 256-bit dHash (near-duplicates removed from valid/test). A fine-tuned v2 scored higher on hand-drawn data but missed whole circuits on real photos, so `v1clean` is the production model.

## Quick start (everything local, one command)

Requirements: Docker Desktop (running) and Node.js 18+.

```bat
START_DEMO.bat
```

The script builds the `bordexa-api` image on first run (slow once), starts it on `http://localhost:8000`, installs and starts the site on `http://localhost:3000` and opens `/demo`. Upload a photo, review the parts, press **Download PCB (Gerber)**.

On Windows PowerShell use `npm.cmd` instead of `npm` if scripts are blocked.

## Run it by hand

```bash
# API in Docker
docker build -t bordexa-api .
docker run --rm -p 8000:8000 -e BORDEXA_CORS_ORIGINS=* bordexa-api

# Site
cd website
echo NEXT_PUBLIC_BORDEXA_API=http://localhost:8000 > .env.local
npm install && npm run dev        # http://localhost:3000
```

Without Docker (detection, topology and validation only):

```bash
conda create -n bordexa-gpu python=3.11 -y -c conda-forge --override-channels
conda activate bordexa-gpu
pip install torch --index-url https://download.pytorch.org/whl/cu128   # skip for CPU-only
pip install -r requirements.txt
python test_run.py path/to/photos --json     # overlays and JSON go to ./debug
uvicorn main:app --host 0.0.0.0 --port 8000
```

## Repository structure

```
main.py             FastAPI: /health /process /validate /corrections /export/kicad /export/pcb
test_run.py         batch test: overlays, JSON, sanity checks, summary
Dockerfile          Python + KiCad 6 + Java 25 + Freerouting 2.6.0
START_DEMO.bat      one-click local demo (Windows)
requirements.txt
model/              v1clean weights (production), data.yaml, model cards
schemas/            Pydantic contracts between stages
src/
  detector.py       CircuitDetector (YOLO inference)
  topology.py       CircuitTopologyExtractor (wires → nets)
  validator.py      validate_topology()
  pcb_export.py     placement, Specctra DSN/SES, Freerouting, Gerber + drill
tools/make_pcb.py   builds the board inside KiCad's Python
website/            Next.js site and demo page
docs/               project documentation (PDF)
```

## API

| Method | Path | Returns |
|---|---|---|
| GET | `/health` | `{"status":"ok","detector_loaded":true,"validator_loaded":true}` |
| POST | `/process` | multipart `file` (jpg, jpeg, png, bmp, webp, ≤ 15 MB), query `conf` → detection, topology, validation, review |
| POST | `/validate` | re-validates a topology with the user's overrides |
| POST | `/corrections` | stores a correction |
| POST | `/export/kicad` | `.kicad_sch` |
| POST | `/export/pcb` | `bordexa_pcb.zip` (`gerbers/*`, `board.kicad_pcb`); headers `X-Bordexa-Routed`, `X-Bordexa-Unconnected`, `X-Bordexa-Violations` |

Errors: `400` unsupported / empty / unreadable file, `413` too large, `500` pipeline failure, `503` routing could not run (the message names the Freerouting problem).

## Known limits

- DRC is not run in the Docker demo (Debian's KiCad 6 has no `kicad-cli` DRC). The response reports routed and unrouted nets; run KiCad's Design Rules Checker before ordering.
- Wires cannot be edited in the review UI; values and pin roles can.
- Handwritten values are not read yet (OCR is future work).
- Footprint assumptions (transistor pad order, LED polarity) should be checked against the real parts.
- Best results on plain white paper, good light, whole circuit in frame.

## Cloud path (optional)

The detector also runs on an AWS SageMaker Serverless endpoint (Docker image on ECR, `/ping` + `/invocations`) with S3 presigned uploads and Lambda, and gives detections identical to the local model. It is not needed for the demo. No AWS keys belong in the repository or the browser.

## Documentation

| Document | Phase |
|---|---|
| System Analysis & Design | 4 |
| Testing & QA | 6 |
| User Manual · Technical Documentation · Final Presentation · Infographic | 7 |

## Team

| Member | Role | Contribution |
|---|---|---|
| Mohamed Ashraf | Team lead | Data cleaning & CGHD import, leakage check, transfer learning, model selection, pipeline integration, KiCad & PCB export, website, documentation |
| Youssef Hany | Cloud | Docker / ECR / SageMaker Serverless, S3 + Lambda inference path, cloud/local parity, monitoring |
| Bassant Yasser | Modeling | Hand-drawn fine-tuning (v2), evaluation, v1clean vs v2 comparison |
| Abdelaziz Ibrahim | Topology | Topology extraction, net building, schemas, FastAPI service, test runner |
| Menna Allah Khaled | Validation | Validator (rules + PySpice), review/correction UI, correction log |

## License & data

Public datasets used for training are CC BY 4.0 (CGHD and Roboflow Universe sources); see the documentation for credits.
