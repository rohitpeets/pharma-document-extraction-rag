# pharma-document-extraction-rag

Notebooks from my externship with a pharmaceutical client (via Extern) on getting text out of pharmaceutical PDFs and making it searchable with retrieval-augmented generation (RAG).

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

## Benchmark (synthetic, Oct 2026)

The externship pipeline ran on client documents that can't be published, so I measured its final code on a **synthetic** benchmark instead. Every document is generated with fictional companies and vendors (e.g. "Northwind Biologics"); **it contains no client documents or data**. The set is generated from a fixed seed and frozen with a SHA-256 manifest (`set_sha256 90bc753f…9ab4`). Results come from the pipeline's own functions, run offline on CPU.

**Segmentation** of merged PDF batches (48 dossiers, 2,012 pages, 738 document boundaries, 6 of them noisy scans), header rules only:

| Subset | Boundaries | Precision | Recall | F1 [95% CI] | Model calls |
|---|---|---|---|---|---|
| All | 738 | 0.85 | 0.96 | 0.905 [0.88, 0.93] | 0 |
| Digital (42) | 675 | 0.87 | 0.97 | 0.917 [0.89, 0.94] | 0 |
| Scanned (6) | 63 | 0.70 | 0.90 | 0.786 [0.73, 0.83] | 0 |

The rules decide 1,561 of 1,964 page transitions on their own, leaving 403 for the LLM fallback instead of 2,012 calls for one call per page (80% fewer). The fallback's own accuracy isn't measured here.

**Boilerplate removal** (42 digital dossiers, 1,832 pages): 0 of 17,145 value-bearing lines and 0 of 25,272 body lines lost. It removed 1,342 of 7,484 letterhead/footer lines (18%), so the rule is safe but conservative.

**ID retrieval** (320 near-identical certificates of analysis, 438 queries that write the lot number or document code differently from the document). Adding separator-free identifier variants to the BM25 tokenizer lifted rank-1 accuracy on separator-free queries from 0.02 to 0.37 (n=189), and on all reformatted queries from 0.26 to 0.42 (n=438). Two limits found: IDs split by spaces in the query still fail, and a plain BM25 baseline over whole documents scores 0.56 on the same queries, so the pipeline's chunking and routing cost more than the variants recover. The dense (bge-small) arm wasn't measured here.

These are synthetic documents, so the numbers show how the methods handle specific failure modes (merged batches, repeated letterheads, reformatted and near-duplicate IDs), not accuracy on the client's documents.
