# 💊 PharmaDocChat: RAG Chatbot for Pharmaceutical (SDF) Documents

Upload digital or scanned pharmaceutical PDFs, ask questions in plain language, and get answers that **cite the exact file, document type and pages** they came from, plus a confidence score. Includes a full evaluation suite with a 36-question ground-truth test set.

> Learning and portfolio project. **Not a validated system. Do not use for GxP release decisions.**

## Pipeline

```
PDF → text / OCR → page typing + blob segmentation → chunking → embeddings
    → FAISS → query routing → retrieval → grounded prompt → LLM → answer + sources + confidence
```

## Stack (all open source / free to run)

| Layer | Choice |
|---|---|
| PDF parsing | PyMuPDF, with Tesseract OCR (plus image clean-up) for scanned pages |
| Document typing | Zero-shot page classifier (embedding similarity + keyword cues); splits multi-document PDFs |
| Embeddings | `BAAI/bge-small-en-v1.5` |
| Vector search | FAISS `IndexFlatIP` (cosine) with file / document-type filters |
| LLM | `gpt-oss-20b` on Groq (free tier) with fallbacks, or local Qwen2.5-1.5B-Instruct |
| UI | Gradio |

**Recognised document types:** Cover Letter, Certificate of Quality, Certificate of Analysis, Packaging Specification, BSE/TSE Declaration, Sterilization Certificate, Change Notification, and Multi-Document Blob (split into its parts).

## Key features

- **Scanned + digital PDFs**: OCR is decided per page, so mixed documents work
- **Page-accurate citations**: every chunk tracks its start and end page
- **Query router**: narrows search to the right file using named-document detection and document centroids
- **Grounded answers**: the model must answer only from numbered passages, or say it could not find the answer
- **Follow-up questions** are rewritten into standalone queries
- **Confidence score** based on retrieval quality

## Evaluation (36 questions, 7 synthetic PDFs, 20 pages, 8 scanned)

Run with the local Qwen2.5-1.5B model:

| Metric | Result |
|---|---|
| Page document-type accuracy | 100% |
| Exact blob segmentation | 7/7 PDFs |
| Recall@1 / @3 / @5 | 64.5% / 90.3% / 93.5% |
| MRR | 0.755 |
| Routing accuracy | 93.5% |
| Answer accuracy (overall) | 93.9% |
| Answer accuracy digital / scanned | 93.8% / 94.1% |
| Correct refusals (unanswerable questions) | 33% (1 of 3) |
| Mean / p95 latency | 2.4 s / 4.5 s |

The test set includes degraded scans and look-alike distractor documents on purpose. Refusal behaviour is the weakest area; see the limitations below.

## Setup

```bash
git clone https://github.com/<your-username>/PharmaDocChat-RAG.git
cd PharmaDocChat-RAG
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**Install Tesseract OCR** (system package, required for scanned PDFs):
- Ubuntu/Debian: `sudo apt-get install tesseract-ocr`
- macOS: `brew install tesseract`
- Windows: install from the [UB Mannheim builds](https://github.com/UB-Mannheim/tesseract/wiki) and add it to PATH

**Optional, for the Groq LLM:** create a free key at [console.groq.com](https://console.groq.com) and set it:

```bash
export GROQ_API_KEY="your_key_here"     # Windows PowerShell: $env:GROQ_API_KEY="your_key_here"
```

Without a key, the notebook falls back to the local Qwen model.

## Usage

The notebook was developed in Google Colab. Open `PharmaDocChat.ipynb` (locally or in Colab) and run the cells in order. The last cell launches a Gradio app: upload PDFs, ask questions, and inspect the evidence panel. The notebook also generates the test PDFs and ground truth in `test_set/`.

Never commit your API key. Keep it in an environment variable.

## Known limitations

- OCR quality depends on scan resolution; faint or handwritten pages may need stronger preprocessing
- Tables are read as plain text and can lose structure
- Document typing is zero-shot and tuned on a small synthetic set
- Confidence reflects retrieval strength, not factual correctness
- Scale: for 1,000+ PDFs use HNSW/IVF-PQ, a cross-encoder re-ranker and hybrid BM25 + dense retrieval
- English only

## License

MIT
