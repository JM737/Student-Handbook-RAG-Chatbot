# RAG Parameter Optimization and CPU-GPU Benchmarking for JRU Documents

> **Academic learning activity — not a full research study.** The professor provided the experiment notebook, source documents, and test-question workbook for this assignment. The goal was to learn retrieval-augmented generation (RAG), experiment with chunking and retrieval settings, and compare CPU and GPU runs. The supplied notebook code is not presented as independently authored.

## Project snapshot

| | |
|---|---|
| **Task** | Compare RAG configurations for answering questions from four JRU student-information documents, including latency and an automatic answer-quality heuristic. |
| **Algorithm(s)** | `all-MiniLM-L6-v2` sentence embeddings, Chroma vector retrieval, and Llama 3.1 8B Instruct generation (local Hugging Face on GPU or Groq on CPU). |
| **Data** | Four professor-provided PDFs totaling 158 pages, plus a test-question/evidence workbook. The source documents are packaged in `UNDEV_RAG_Experiment_Data.zip`. |
| **Target** | No supervised prediction target. The output is a natural-language answer, evaluated with an instructional heuristic. |
| **Workflow** | Load documents and questions, vary chunk size/overlap/top-k, rebuild the vector index, answer three questions over three timed repetitions after a warm-up, and compare quality and timing. |
| **Reported results** | Of six retained GPU runs, `ESD_LOW` had the top automatic score (78.4/100) at 16.639 s mean response time; run A was fastest (13.245 s; 63.6/100). CPU measurements were unavailable, so no CPU-GPU speedup was calculated. |
| **Tools** | Python, Google Colab, Hugging Face Transformers, Sentence Transformers, LangChain, Chroma, Groq, pandas, and Excel. |
| **Scope** | Course exercise focused on RAG parameter tuning, answer-quality heuristics, timing methodology, and CPU/GPU benchmarking. |

**View the activity paper:** [Open the PDF](UNDEV_RAG_Experiment_Report.pdf)

## Abstract

This course activity examines chunking and retrieval settings for a RAG question-answering workflow over four JRU documents. The professor supplied the source materials, test workbook, and starter notebook. The notebook embeds text with `all-MiniLM-L6-v2`, stores vectors in Chroma, retrieves the top-k chunks, and generates answers with Llama 3.1 8B Instruct. The report summarizes six retained GPU configurations and their recorded timing and heuristic quality scores. `ESD_LOW` received the highest automatic score (78.4/100), while A had the shortest average response time (13.245 seconds). Seven CPU configurations failed before measurements because an `embeddings` object was undefined. The activity therefore provides no paired CPU-GPU speedup result, and its heuristic scores do not establish factual answer accuracy.

## 1. Introduction

RAG combines semantic retrieval from source documents with language-model answer generation. Chunk size, overlap, and the number of retrieved passages can affect both the evidence available to answer a question and the time required to process it.

This activity compares seven parameter configurations over JRU elementary, junior high, senior high, and college documents. It explores answer-quality and latency trade-offs and attempts a CPU-GPU comparison. The report distinguishes successful GPU measurements from failed CPU runs, so missing values are not treated as zero.

## Materials and attribution

The **professor provided the notebook, source documents, and test-question workbook**. The supplied code is not claimed as independently authored. The course objective was to follow the experimental workflow, interpret the results, and understand the impact of RAG settings and runtime choices.

The source data ZIP contains these five files:

- `JHS-GI-2026-2027.pdf`
- `SHS-GI-2026-2027.pdf`
- `ESD-GI-2026-2027.pdf`
- `2024-2025-COL-Student-Handbook.pdf`
- `UNDEV_RAG_TestQuestions.xlsx`

The ZIP is included in this repository. The notebook expects the four PDFs and workbook to be uploaded to Colab (or placed in the configured source directory). The separate `UNDEV_RAG_Experiment_Results.xlsx` is an available results workbook. The report references additional CSV logs from the original runs; those CSV files are not present as separate repository files.

## 2. Methods

### Data and features

The four PDFs contain 158 pages in total: 41 college handbook pages, 24 ESD pages, 35 JHS pages, and 58 SHS pages, according to the report. The test workbook contains three fixed SHS questions spanning easy, average, and difficult tasks, with reference answers and evidence units. This is a retrieval-and-generation task, not a conventional tabular prediction task.

| Data role | Fields / details |
|---|---|
| Inputs | Source-document text chunks and user questions. The workbook supplies question IDs, levels, expected answers, evidence units, and source-page references. |
| Output | Generated answer grounded in retrieved document chunks. |
| Source | Professor-provided ZIP: [`UNDEV_RAG_Experiment_Data.zip`](UNDEV_RAG_Experiment_Data.zip). |

### Preparation and modeling workflow

1. Load the four PDFs and test-question workbook.
2. Extract document text and split it into overlapping character-based chunks.
3. Embed chunks with `sentence-transformers/all-MiniLM-L6-v2` and store them in Chroma.
4. Rebuild the index for each configuration and retrieve the configured top-k chunks.
5. Generate answers using local 4-bit Llama 3.1 8B Instruct on a GPU, or the Groq API fallback on CPU.
6. Use one warm-up, then time three questions with three repetitions per configuration.
7. Compare indexing, retrieval, generation, response time, evidence coverage, retrieval hits, and an automatic answer-quality score.

The matrix contains seven runs: `SHS_BASE` (1000/200/3), `ESD_LOW` (1000/100/3), A (400/50/3), B (800/100/3), C (1200/150/3), D (800/200/3), and E (800/100/5), where each tuple is chunk size / overlap / top-k.

### Technologies

- **Python** for document processing, experiment orchestration, scoring, and timing.
- **Google Colab / Jupyter Notebook** for the guided runs on CPU and GPU runtimes.
- **Transformers, Sentence Transformers, LangChain, Chroma, and Groq** for model loading, embeddings, retrieval, and answer generation.
- **pandas and Excel** for test data, experiment summaries, and results review.

## 3. Results

The following measurements are reported from the retained GPU session. The quality values are heuristic scores out of 100, not percentages of factually correct answers.

| Run | Chunk / overlap / k | Chunks | Index (s) | Response (s) | Automatic score (/100) |
|---|---:|---:|---:|---:|---:|
| ESD_LOW | 1000 / 100 / 3 | 437 | 1.749 | 16.639 | 78.4 |
| A | 400 / 50 / 3 | 1001 | 3.152 | 13.245 | 63.6 |
| B | 800 / 100 / 3 | 536 | 1.972 | 16.321 | 70.6 |
| C | 1200 / 150 / 3 | 368 | 1.479 | 17.402 | 75.0 |
| D | 800 / 200 / 3 | 586 | 2.308 | 20.257 | 64.0 |
| E | 800 / 100 / 5 | 536 | 2.029 | 20.076 | 69.8 |

`ESD_LOW` had the highest score among the retained GPU runs. Within the prescribed A–E configurations, C had the highest score, while A had the shortest response time. The CPU session recorded seven failures caused by `NameError: embeddings is not defined`; it contains no valid CPU benchmark times. Thus, CPU-GPU speedup is **not available**.

### Reproducibility note

The notebook performs three question timings with three repetitions after a warm-up. The paper says the GPU outputs are retained, but the CPU initialization failed before benchmarking. Exact timings depend on the Colab hardware and API runtime. The report describes the evaluation score as a heuristic combining evidence-unit coverage, answer/reference embedding similarity, and a retrieval hit indicator; it is not an independently validated accuracy metric.

## 4. Discussion and limitations

The retained GPU observations show a trade-off between response time and the notebook's automatic score. They also show that changing chunk settings can change chunk count and runtime. The reported results support only provisional choices for the tested workload.

This is a **course learning activity**, not a fully fledged research study. The professor supplied the data and starter code, and the assignment focused on learning the concepts and following the workflow. The report uses only three fixed questions, and its quality score is heuristic. The GPU run completed for six configurations, but the CPU run failed for all seven; consequently, the experiment cannot establish CPU-GPU speedup or compare hardware performance. The recorded model-load cost and observed timings also depend on the runtime environment.

## Reproduction

Open [`UNDEV_RAG_Experiment_Notebook.ipynb`](UNDEV_RAG_Experiment_Notebook.ipynb) in Google Colab. Upload [`UNDEV_RAG_Experiment_Data.zip`](UNDEV_RAG_Experiment_Data.zip), extract its four PDFs and `UNDEV_RAG_TestQuestions.xlsx`, then run the notebook cells in order. The paper and results workbook are available as [`UNDEV_RAG_Experiment_Report.pdf`](UNDEV_RAG_Experiment_Report.pdf) and [`UNDEV_RAG_Experiment_Results.xlsx`](UNDEV_RAG_Experiment_Results.xlsx).

The notebook's first setup cell installs the dependencies. A GPU run requires access to the gated Hugging Face model and a Colab secret named `HF_TOKEN`. The CPU fallback requires a Colab secret named `GROQ_API_KEY`. Do not commit API credentials. To produce a CPU-GPU comparison, first fix the CPU initialization error (`embeddings` undefined), then rerun the same configurations on CPU and GPU and compare matched settings.

## Repository files

| File | Purpose |
|---|---|
| [`UNDEV_RAG_Experiment_Notebook.ipynb`](UNDEV_RAG_Experiment_Notebook.ipynb) | Professor-provided experiment notebook |
| [`UNDEV_RAG_Experiment_Data.zip`](UNDEV_RAG_Experiment_Data.zip) | Source PDFs and professor-provided test-question workbook |
| [`UNDEV_RAG_Experiment_Results.xlsx`](UNDEV_RAG_Experiment_Results.xlsx) | Available experiment results workbook |
| [`UNDEV_RAG_Experiment_Report.pdf`](UNDEV_RAG_Experiment_Report.pdf) | Paper describing the method, results, and limitations |
| `README.md` | Activity overview, methods, results, attribution, and reproduction notes |

The CSV run logs mentioned in the paper are not included as separate files. The CPU log is described in the paper but contains failed-run records without benchmark measurements.

## Citation and academic integrity

Retain the attribution that the professor supplied the experiment notebook, documents, and test-question workbook. Do not present supplied code or materials as independently authored. The paper lists Jermaine Billones, Aniel Cordova, and Jossephine Yvonne Garcia as authors and describes their respective roles in the CPU experiment, GPU experiment, debugging, and paper preparation.

## License

No license is specified for the repository or professor-provided materials. Obtain permission from the instructor before redistributing or reusing course materials outside the intended academic context.
