# pharma-document-extraction-rag

Notebooks from my Pharma externship (via Extern) on getting text out of pharmaceutical PDFs and making it searchable with retrieval-augmented generation (RAG).

The work is split into two parts:

1. **Extraction.** Pull text and layout from PDFs that range from clean digital files to scanned pages.
2. **Retrieval.** Chunk, embed and index the extracted text so questions can be answered against the documents.

## Notebooks

| # | Notebook | What it does |
|---|---|---|
| 01 | [`extraction/01_pdf_extraction_pipeline.ipynb`](extraction/01_pdf_extraction_pipeline.ipynb) | Extraction pipeline built on PyMuPDF, OpenCV and pytesseract |
| 02 | [`extraction/02_pymupdf_regex_field_extraction.ipynb`](extraction/02_pymupdf_regex_field_extraction.ipynb) | Extracts text with its position using PyMuPDF, then pulls fields with regex |
| 03 | [`ocr/03_ocr_engine_benchmark.ipynb`](ocr/03_ocr_engine_benchmark.ipynb) | Runs Tesseract, PaddleOCR and EasyOCR on the same documents and compares them |
| 04 | [`retrieval/04_chunking_strategy_benchmark.ipynb`](retrieval/04_chunking_strategy_benchmark.ipynb) | Compares chunking strategies using LlamaIndex, Chroma and Gemini |
| 05 | [`retrieval/05_llamaindex_pdf_retrieval.ipynb`](retrieval/05_llamaindex_pdf_retrieval.ipynb) | Retrieves over PDFs with LlamaIndex and PyMuPDF |
| 06 | [`retrieval/06_advanced_retrieval_optimization.ipynb`](retrieval/06_advanced_retrieval_optimization.ipynb) | Retrieval optimization techniques in LlamaIndex (see attribution) |

## Running

Each notebook is written for Google Colab. The notebooks that call Gemini read the key from Colab Secrets:
add a secret named `GOOGLE_API_KEY` (key icon in the Colab sidebar) before running them.

Outputs are cleared in this repo. To see results, run the notebooks on your own PDFs.

## Attribution

Notebook 06 builds on scaffolding from the Extern program's course material. About a third of its cells are adapted from
the instructor-provided "Advanced PDF Retrieval Optimization with LlamaIndex" notebook, and the rest are my own additions.
Notebooks 01 to 05 are my own work.
