# Document-Grounded Question Answering with Retrieval-Augmented Generation

> **Academic learning activity — not a full research study.** The professor provided the handbook PDF, chunk-configuration workbook, and starter Jupyter notebook for this assignment. The goal was to learn a document-based retrieval-augmented generation (RAG) workflow. The supplied notebook code is not presented as independently authored.

## Project snapshot

| | |
|---|---|
| **Task** | Build a prototype that answers questions using evidence retrieved from a school handbook PDF. |
| **Algorithm(s)** | Dense semantic retrieval with `all-MiniLM-L6-v2` embeddings and FAISS `IndexFlatIP`; answers generated with `openai/gpt-oss-20b` through Groq. |
| **Data** | Professor-provided JRU ESD General Information handbook for 2026–2027 (`ESD-GI-2026-2027.pdf`); 26 pages, with extractable text from 24 pages. |
| **Target** | No supervised prediction target. The system returns a grounded natural-language answer to a user question. |
| **Workflow** | Extract PDF text by page, normalize whitespace, create overlapping chunks, embed and index them, retrieve the top three chunks, build a token-limited prompt, and generate an answer with source references. |
| **Reported results** | 61 chunks; embedding matrix shape `(61, 384)`; embedding took 15.982 seconds on CPU; FAISS index construction took 0.0516 seconds in the recorded run. Answer accuracy was not systematically evaluated. |
| **Tools** | Python, Google Colab, Sentence Transformers, FAISS, pypdf, Groq API/client, gpt-oss tokenizer, pandas, and Excel. |
| **Scope** | Course activity focused on RAG, semantic search, chunking, vector indexing, prompt construction, and evidence traceability. |

**View the activity paper:** [Open the PDF](BillonesJermaine_IEEE_Report_Education_RAG(2).pdf)

## Abstract

This course activity implements a document-grounded question-answering prototype for a school handbook. The professor supplied the handbook PDF and starter notebook. The notebook extracts page text, divides it into overlapping character-based chunks, embeds each chunk with `all-MiniLM-L6-v2`, and indexes the vectors with FAISS. For a question, it retrieves up to three chunks and sends the evidence in a token-limited prompt to `openai/gpt-oss-20b` hosted through Groq. The recorded run processed a 26-page PDF, extracted text from 24 pages, and produced 61 chunk vectors of 384 dimensions. These outputs demonstrate that the indexing workflow ran; the report does not provide a labeled benchmark or systematic evaluation of answer correctness, so they do not establish reliability.

## 1. Introduction

Finding a specific date, requirement, or procedure in a long handbook can require manually locating and interpreting relevant sections. Retrieval-augmented generation (RAG) combines document search with language-model generation: the system retrieves passages from a selected source and gives them to a model as evidence for its response.

The activity explores a compact, single-PDF RAG pipeline. It focuses on how text extraction, chunk size and overlap, semantic embeddings, vector search, source metadata, and prompt constraints work together. The prompt instructs the model to answer from the retrieved passages, avoid unsupported guesses, and indicate when the evidence is insufficient.

## Materials and attribution

The **professor provided the handbook PDF, chunk-configuration workbook, and starter notebook**. The supplied code is not claimed as independently authored. The learning objective was to follow the workflow, understand the RAG components, and interpret the recorded outputs.

The notebook uses an uploaded PDF named `ESD-GI-2026-2027.pdf` as its source. The attached workbook is `Chunk_Configuration(2).xlsx`; it documents chunk configuration, but it is **not** the chunk-inspection export named in the paper (`ESD-GI-2026-2027_chunks_inspection.xlsx`). That generated inspection workbook is not included in the supplied files. The paper, source PDF, notebook, and configuration workbook are attached to the assignment, but only this README is currently present in the project folder. Add the attachments to the `files/` folder using the filenames listed below for the relative repository links to resolve.

## 2. Methods

### Data and features

The source is the 2026–2027 ESD General Information handbook. The notebook extracts text from each PDF page and retains page metadata for traceability. The report records 26 pages, with text extracted from 24. The workflow does not include OCR, so content on pages without extractable text may be missing from retrieval.

| Data role | Fields / details |
|---|---|
| Predictors (`X`) | No fixed tabular predictors. Search operates on embedded text chunks and the user’s question. |
| Target (`y`) | No supervised target; output is a natural-language response grounded in retrieved handbook passages. |
| Source | Professor-provided `ESD-GI-2026-2027.pdf`, a 26-page PDF. The PDF is included in `files/`. |

### Preparation and modeling workflow

1. Upload and validate a handbook PDF in the notebook.
2. Extract page text and normalize whitespace.
3. Split each page into overlapping character chunks (default size 1,000; overlap 200).
4. Encode chunks with `all-MiniLM-L6-v2` and build a FAISS inner-product index from normalized vectors.
5. Encode each question and retrieve up to three most similar chunks with page and chunk metadata.
6. Construct a prompt within a 4,096-token input budget and send it to `openai/gpt-oss-20b` through Groq.
7. Display the answer, retrieved sources, and prompt for inspection.

### Technologies

- **Python** for document processing, embeddings, retrieval, and API calls.
- **Google Colab / Jupyter Notebook** for the guided workflow and interactive questions.
- **pypdf, Sentence Transformers, FAISS, pandas, and the Groq Python client** for PDF extraction, embeddings, indexing, tabular export, and generation.
- **Excel** for reviewing chunk configuration and exported chunk metadata.

## 3. Results

The following are implementation outputs reported in the paper, not measures of answer quality:

| Model / run | Recorded output | Value |
|---|---|---:|
| Handbook text extraction and chunking | Pages with extracted text / total pages | 24 / 26 |
| Chunking | Chunks generated | 61 |
| Embedding | Vector dimensions / number of chunks | 384 / 61 |
| Embedding | Recorded CPU time | 15.982 s |
| FAISS indexing | Recorded index construction time | 0.0516 s |

The run shows that text extraction, chunk creation, embedding, and index construction completed for the supplied PDF. It does not establish that answers are correct or complete.

### Reproducibility note

The report describes a 26-page source PDF called `ESD-GI-2026-2027.pdf`. The attached source file has the repository filename `ESD-GI-2026-2027(3).pdf`; use it as the PDF uploaded when running the notebook. The notebook's captured outputs are from a recorded execution and may not reproduce identical timings or outputs in another environment. The report identifies `ESD-GI-2026-2027_chunks_inspection.xlsx` as an export, but that generated file is not among the supplied attachments. `Chunk_Configuration(2).xlsx` is included and is a separate configuration workbook.

## 4. Discussion and limitations

This activity demonstrates the main stages of a small RAG pipeline and how page/chunk metadata can help a reader inspect retrieved evidence. The chunk export/configuration work also illustrates how document segmentation affects what a search system can retrieve.

This is a **course learning activity**, not a fully fledged research study. The professor supplied the data and starter code, and the assignment focused on learning the concepts and following the workflow. The report describes one handbook and one recorded run; two pages did not yield extractable text, and OCR is not implemented. Page-local character chunks may flatten table layouts or separate related statements. The report does not include a labeled question set, retrieval precision/recall, answer-quality scores, human evaluation, or tests of abstention on unanswerable questions. The reported timings are from one runtime and are not general performance guarantees.

## Reproduction

Open [`PT_F1_BILLONES_JERMAINE_FINAL_GROQ(2).ipynb`](files/PT_F1_BILLONES_JERMAINE_FINAL_GROQ(2).ipynb) in Google Colab or Jupyter. In Colab, upload `ESD-GI-2026-2027(3).pdf` when prompted, or update the PDF path/name in the notebook. The attached [`Chunk_Configuration(2).xlsx`](files/Chunk_Configuration(2).xlsx) is a configuration workbook; the generated chunk-inspection workbook described in the paper is not included. **The input PDF, notebook, workbook, and paper are not currently present in this project folder.** Add the supplied attachments to `files/` before using the relative links below.

The notebook uses a Groq API key stored as a Colab secret. Set up your own key as a secret named `GROQ_API_KEY`; never commit a key to the repository. Install the notebook's dependencies in the runtime (the exact notebook setup cells are authoritative):

```bash
pip install pypdf sentence-transformers faiss-cpu groq transformers pandas openpyxl
```

Run the notebook cells in order. The recorded configuration uses chunk size 1,000 characters, overlap 200 characters, top-k 3, and a 4,096-token input budget. The language-model call requires internet access and a valid Groq account/API key. Reproduced timings will vary by environment.

## Repository files

| File | Purpose |
|---|---|
| `files/PT_F1_BILLONES_JERMAINE_FINAL_GROQ(2).ipynb` | **Not currently in project folder.** Professor-provided notebook used for the learning activity. |
| `files/ESD-GI-2026-2027(3).pdf` | **Not currently in project folder.** Professor-provided handbook PDF used as the RAG source. |
| `files/Chunk_Configuration(2).xlsx` | **Not currently in project folder.** Professor-provided chunk-configuration workbook. |
| `files/BillonesJermaine_IEEE_Report_Education_RAG(2).pdf` | **Not currently in project folder.** Activity paper describing the workflow and reported outputs. |
| `README.md` | Activity overview, methods, results, attribution, and limitations |

**Not included:** the paper's generated `ESD-GI-2026-2027_chunks_inspection.xlsx` export. It is distinct from the included chunk-configuration workbook.

## Citation and academic integrity

When reusing this repository, retain the attribution that the professor supplied the source PDF, configuration workbook, and starter notebook. Do not present the supplied code or course materials as independently authored. The student's work represented here is completion and interpretation of the assigned workflow and documentation of its reported outputs and limitations.

## License

No license is specified for this repository or its professor-provided course materials. Obtain permission from the instructor before redistributing or reusing those materials outside the intended academic context.
