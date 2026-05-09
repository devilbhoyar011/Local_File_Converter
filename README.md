# Local_File_Converter
Don't share your files over the servers just convert it locally
# Multimodal File-to-Markdown Pipeline

Local, free, OOP-based pipeline that converts any file type to LLM-optimised Markdown.
Reduces token bloat by **50–90%** using perplexity pruning, DOM trimming, and KV table restructuring.

---

## Architecture

```
                         ┌─────────────────────────────────────┐
                         │         FileOrchestrator             │
                         │  (orchestrator.py)                   │
                         │                                      │
  File (BytesIO) ───────►│ 1. Magic byte detection              │
                         │ 2. StrategyFactory.get_strategy()    │
                         │ 3. strategy.convert()                │
                         │ 4. MarkdownOptimizer.optimize()      │
                         │ 5. SemanticCache.store()             │
                         └───────────────┬─────────────────────┘
                                         │ delegates to
                    ┌────────────────────┼────────────────────┐
                    │                    │                    │
           ┌────────▼──────┐   ┌────────▼──────┐   ┌────────▼──────┐
           │ OfficeStrategy│   │  PDFStrategy   │   │  WebStrategy  │
           │MarkItDown     │   │ Simple→PyMuPDF │   │ trafilatura   │
           │ Kreuzberg     │   │ Complex→MinerU │   │ markdownify   │
           └───────────────┘   └───────────────┘   └───────────────┘
                    │                    │                    │
           ┌────────▼──────┐   ┌────────▼──────┐   ┌────────▼──────┐
           │ ImageStrategy │   │ AudioStrategy  │   │ VideoStrategy │
           │ EasyOCR(P1)   │   │ FFmpeg→WAV     │   │ FFmpeg audio  │
           │ Qwen2.5VL(P2) │   │ Whisper ASR    │   │ Whisper ASR   │
           │ TRIM compress │   │ Timestamped MD │   │ OpenCV I-frame│
           └───────────────┘   └───────────────┘   │ K-means scene │
                                                    │ Ollama VLM    │
                                                    └───────────────┘

Security (all in-memory):
  .docx/.xlsx/.pptx → msoffcrypto-tool (AES-256 / RC4)
  .pdf              → PyMuPDF + qpdf fallback
  .zip              → pyzipper (AES-128/192/256)
  .7z               → 7-Zip binary subprocess

Token Optimisation Pipeline:
  1. Markdown Table → KV format   (−50% on wide tables)
  2. LLMLingua-2 pruning          (−50–80% overall, near-zero quality loss)
  3. ChromaDB semantic cache      (zero tokens on duplicate queries)

Async Infrastructure:
  cpu_tasks   → OfficeStrategy, WebStrategy, ArchiveStrategy
  gpu_tasks   → ImageStrategy, complex PDFStrategy
  media_tasks → AudioStrategy, VideoStrategy
```

---

## Quickstart (Local, No Cloud)

### 1. Install System Dependencies

```bash
# Ubuntu/Debian
sudo apt install ffmpeg qpdf p7zip-full tesseract-ocr

# macOS (Homebrew)
brew install ffmpeg qpdf p7zip tesseract
```

### 2. Install Ollama (Local VLM)

```bash
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull qwen2.5vl:7b     # Vision LLM (~4GB)
ollama pull llama3.2:3b      # Text LLM  (~2GB)
```

### 3. Python Dependencies

```bash
python -m venv venv
source venv/bin/activate

pip install -r requirements.txt

# Optional: MinerU for complex PDFs (GPU recommended)
pip install magic-pdf[full]
```

### 4. Single File (Synchronous)

```bash
python main.py convert report.pdf --stats
python main.py convert encrypted.docx --password secret -o output.md
python main.py convert page.html --query "What is the pricing?"
python main.py convert lecture.mp4
```

### 5. Batch Convert Folder

```bash
python main.py batch ./documents --ext pdf docx html -o ./markdown_output
```

### 6. Async with Celery (Production)

```bash
# Start infrastructure
docker compose up -d rabbitmq redis

# Start workers
celery -A workers.celery_app worker -Q cpu_tasks -c 8 &
celery -A workers.celery_app worker -Q gpu_tasks -c 2 &
celery -A workers.celery_app worker -Q media_tasks -c 2 &

# Submit jobs programmatically
python -c "
from workers.celery_app import submit_file
task = submit_file('report.pdf', query='What is revenue?')
result = task.get(timeout=120)
print(result['markdown'])
"

# Monitor at http://localhost:5555 (Flower dashboard)
```

---

## Programmatic API

```python
import io
from pipeline.orchestrator import FileOrchestrator

orchestrator = FileOrchestrator()

# From file path
result = orchestrator.process_file("report.pdf", password="secret")
print(result.markdown)
print(f"Tokens: {result.token_estimate:,}")
print(f"Engine: {result.metadata['engine']}")

# From bytes
with open("image.png", "rb") as f:
    stream = io.BytesIO(f.read())

result = orchestrator.process(stream, "image.png")
```

---

## Adding a New Format (Open/Closed Principle)

1. Create `pipeline/strategies/my_format_strategy.py`
2. Subclass `ConversionStrategy`, implement `supported_mime_types` and `convert()`
3. Register in `StrategyFactory._register_defaults()`:

```python
from pipeline.strategies.my_format_strategy import MyFormatStrategy
# (auto-registered via supported_mime_types property)
```

Zero changes to Orchestrator or Factory core logic.

---

## Token Reduction Reference

| Technique | Reduction | Source |
|---|---|---|
| HTML DOM pruning (trafilatura) | Up to 80% | Paper ref #3, #4 |
| TRIM visual token compression | Up to 60% | Paper ref #47 |
| Table → KV restructuring | ~50% on wide tables | Paper ref #67, #68 |
| LLMLingua-2 perplexity pruning | 50–80% | Paper ref #65 |
| Semantic cache (zero tokens) | 100% on cache hit | Paper ref #63 |

---

## Config Tuning (`config.py`)

| Setting | Default | Description |
|---|---|---|
| `ollama.vision_model` | `qwen2.5vl:7b` | VLM for image/video |
| `whisper.model_size` | `base` | `tiny`→`large` (speed/accuracy trade) |
| `token_opt.compression_ratio` | `0.5` | LLMLingua target (0.3=aggressive) |
| `token_opt.complexity_threshold` | `5` | Images/page to trigger MinerU |
| `chroma.similarity_threshold` | `0.92` | Cache hit cosine similarity |
| `max_video_frames` | `30` | K-means keyframe budget |

---

## File Structure

```
multimodal_pipeline/
├── config.py                     # All settings (local/free defaults)
├── main.py                       # CLI entry point
├── requirements.txt
├── docker-compose.yml            # RabbitMQ + Redis + Flower
├── pipeline/
│   ├── orchestrator.py           # Central dispatch hub
│   ├── factory.py                # Magic byte detection + Strategy registry
│   ├── strategies/
│   │   ├── base.py               # Abstract ConversionStrategy
│   │   ├── office_strategy.py    # DOCX/XLSX/PPTX (MarkItDown + Kreuzberg)
│   │   ├── pdf_strategy.py       # PDF routing (PyMuPDF4LLM / MinerU)
│   │   ├── web_strategy.py       # HTML DOM pruning (trafilatura)
│   │   ├── image_strategy.py     # OCR + VLM dual-pass (EasyOCR + Ollama)
│   │   ├── audio_strategy.py     # FFmpeg + Whisper ASR
│   │   ├── video_strategy.py     # Keyframe + VLM + Whisper fusion
│   │   └── archive_strategy.py   # Encrypted ZIP/7z recursive dispatch
│   ├── security/
│   │   ├── office_decryptor.py   # msoffcrypto in-memory AES/RC4
│   │   ├── pdf_decryptor.py      # PyMuPDF + qpdf
│   │   └── archive_decryptor.py  # pyzipper + 7-Zip subprocess
│   └── optimization/
│       └── optimizer.py          # Table→KV + LLMLingua + SemanticCache
└── workers/
    └── celery_app.py             # Celery tasks + queue routing
```
