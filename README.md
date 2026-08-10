# Clinical Guidelines RAG

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Fatoomnoour/clinical-guidelines-rag/blob/main/Clinical_Guidelines_RAG_Portfolio_Complete.ipynb)

An end-to-end Retrieval-Augmented Generation (RAG) prototype that answers questions using evidence retrieved exclusively from an uploaded clinical guideline. It returns page-level citations when sufficient evidence is available and abstains when the document does not support an answer.

> **Important:** This is an educational portfolio prototype. It is not a medical device and must not be used as a substitute for professional medical advice, diagnosis, or treatment.

## Project Overview

General-purpose language models may answer medical questions using pretrained knowledge even when the supplied clinical document does not contain supporting evidence. This project reduces that risk by grounding every generated answer in passages retrieved from the uploaded guideline.

The current notebook demonstrates the complete workflow using a hypertension clinical guideline, while allowing the user to upload another clinical-guideline PDF.

## Key Features

- PDF text extraction with page metadata
- Text cleaning and overlapping chunk creation
- Semantic embeddings using Sentence Transformers
- Persistent vector storage using ChromaDB
- Evidence retrieval with distance-threshold filtering
- Duplicate-evidence removal
- Gemini-based grounded answer generation
- Page-level evidence citations
- Safe abstention when evidence is insufficient
- API and generation error handling
- A 20-question evaluation set
- Retrieval-threshold calibration and CSV export
- Interactive Gradio interface

## Safety Behavior

The model receives only the evidence selected from the uploaded guideline and is instructed not to answer from general knowledge.

If the retrieved evidence is insufficient, the system returns:

```text
Status: abstained
Answer: Insufficient evidence in the provided clinical guideline.
```

## Architecture

```text
Clinical Guideline PDF
        ↓
Page-Level Text Extraction
        ↓
Cleaning and Overlapping Chunking
        ↓
Sentence-Transformer Embeddings
        ↓
ChromaDB Vector Store
        ↓
Semantic Evidence Retrieval
        ↓
Threshold Filtering and Deduplication
        ↓
Gemini Grounded Generation
        ↓
Cited Answer or Safe Abstention
```

## Technology Stack

- Python
- Google Colab
- PyMuPDF
- Sentence Transformers
- ChromaDB
- Google Gemini API (`google-genai`)
- Pandas
- Gradio

## Repository Structure

```text
clinical-guidelines-rag/
├── Clinical_Guidelines_RAG_Portfolio_Complete.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── evaluation/
│   ├── evaluation_questions.csv
│   ├── evaluation_results.csv
│   └── threshold_results.csv
└── screenshots/
    ├── interface.png
    ├── answered_example.png
    └── abstained_example.png
```

The evaluation and screenshot directories can be added after running the notebook and exporting its results.

## How to Run

1. Open `Clinical_Guidelines_RAG_Portfolio_Complete.ipynb` in Google Colab using the badge at the top of this page.
2. Create a Gemini API key in Google AI Studio.
3. In Colab, open **Secrets** from the left sidebar.
4. Add a secret named `GEMINI_API_KEY`.
5. Enable notebook access to that secret.
6. Select **Runtime → Run all**.
7. Upload a clinical-guideline PDF when requested, or place it beside the notebook in the runtime.
8. Wait while the notebook extracts the document, creates embeddings, and builds the ChromaDB collection.
9. Review the evaluation outputs and threshold comparison.
10. Launch the Gradio cell and open the generated interface link.

## Environment Setup

The notebook installs its required packages automatically. For a local environment, install them with:

```bash
pip install -r requirements.txt
```

Required packages:

```text
pymupdf
chromadb
sentence-transformers
google-genai
pandas
gradio
```

## Example Questions

### In-Scope Example

```text
What blood pressure target is recommended for adults with hypertension?
```

Expected behavior:

```text
Status: answered
```

The system should return an evidence-grounded answer and the supporting PDF pages.

### Out-of-Scope Example

```text
What is the recommended treatment for migraine?
```

Expected behavior:

```text
Status: abstained
Answer: Insufficient evidence in the provided clinical guideline.
```

## Evaluation

The notebook includes 20 deliberately mixed questions:

- 15 in-scope questions expected to be answered from the hypertension guideline
- 5 out-of-scope questions expected to trigger abstention

It exports the following files after execution:

```text
evaluation_questions.csv
evaluation_results.csv
threshold_results.csv
```

The evaluation workflow records the expected and predicted status, retrieval distance, supporting pages, and whether the status decision is correct. It also compares multiple distance thresholds:

```text
0.35, 0.40, 0.45, 0.50, 0.55, 0.60
```

The final threshold should be selected only after reviewing false answers and false abstentions, not from aggregate accuracy alone.

For full generation-quality checks, set the following notebook variable to `True`:

```python
RUN_GENERATION_EVALUATION = True
```

This sends the evaluation questions through Gemini and therefore consumes API quota.

## Generated Outputs

After a successful run, preserve these outputs for review:

- `evaluation_questions.csv`
- `evaluation_results.csv`
- `threshold_results.csv`
- Screenshot of the Gradio interface
- Screenshot of one grounded answer
- Screenshot of one correct abstention

Do not commit the generated `chroma_db/` directory. It is rebuilt automatically and may be large.

## Data and Privacy

The clinical-guideline PDF is intentionally not included in this repository. Download the required guideline from its official publisher and upload it when the notebook requests a document.

Never commit:

- `GEMINI_API_KEY`
- `.env` or other secrets files
- Private or licensed clinical documents
- Generated ChromaDB files
- Temporary Gradio files

## Current Limitations

- The prototype processes one PDF at a time.
- Retrieval quality depends on the quality of PDF text extraction.
- Scanned PDFs require OCR before reliable use.
- The evaluation set is limited and requires domain-expert review.
- Similarity thresholds may not generalize to different guidelines.
- Generated answers and citations still require human verification.
- The Gradio share link is temporary unless the app is deployed separately.
- The prototype has not been validated for clinical use.

## Future Improvements

- Support multiple clinical guidelines and document collections
- Add hybrid semantic and keyword retrieval
- Add OCR support for scanned documents
- Expand the expert-reviewed evaluation dataset
- Add automated citation and claim verification
- Track guideline title, publisher, and version
- Add permanent deployment and authentication
- Add monitoring for retrieval and generation failures

## Author

**Fatma Nour**

- GitHub: [Fatoomnoour](https://github.com/Fatoomnoour)

## License

This repository is intended for educational and portfolio use. Add a license file before permitting reuse or redistribution.

## Disclaimer

This project is an educational prototype only. It is not a medical device, has not been clinically validated, and must not be used for diagnosis, treatment decisions, emergencies, or as a replacement for a qualified healthcare professional.
