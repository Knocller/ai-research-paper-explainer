# AI Research Paper Explainer & Study Kit Generator

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Knocller/ai-research-paper-explainer/blob/main/AI_Research_Paper_Explainer_GenAI.ipynb)

## Project Overview

An interactive Generative AI application that helps students and researchers understand academic papers through document-based question answering, summarization, flashcards, and study questions.

The application combines Retrieval-Augmented Generation (RAG), semantic search, and a large language model to generate responses using information extracted from uploaded PDF documents.

## Problem Statement

Research papers often contain complex terminology and lengthy explanations that make them difficult to understand.

This project aims to simplify academic reading by providing an interactive interface for exploring research papers and generating study materials.

## Key Features

- Upload and process research papers in PDF format.
- Extract text and document information.
- Ask questions about the uploaded document.
- Retrieve relevant passages using semantic search.
- Display retrieved page numbers alongside answers.
- Generate short summaries from the abstract or first-page text.
- Generate two revision flashcards.
- Generate three practice questions.
- Interact through a Gradio web interface.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| PyMuPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| FAISS | Vector similarity search |
| Qwen 2.5 Instruct | Text generation |
| Hugging Face Transformers | Language model integration |
| PyTorch | Model inference |
| NumPy | Numerical operations |
| Gradio | Interactive web interface |
| Google Colab | Development environment |

## System Architecture

The application follows a Retrieval-Augmented Generation architecture for document-based question answering.

1. Upload a research paper.
2. Extract text using PyMuPDF.
3. Divide the extracted text into overlapping chunks.
4. Generate vector embeddings using Sentence Transformers.
5. Search for relevant passages using FAISS.
6. Provide retrieved context to the Qwen language model.
7. Generate an answer and display retrieved page numbers.

## Models and Retrieval Configuration

| Component | Configuration |
|-----------|---------------|
| Embedding Model | all-MiniLM-L6-v2 |
| Language Model Family | Qwen2.5-Instruct |
| Vector Search | FAISS IndexFlatIP |
| Similarity Method | Inner product on normalized vectors |
| Maximum Chunk Size | 100 words |
| Chunk Stride | 60 words |
| Retrieved Passages | Top 2 |
| Application Interface | Gradio |

## Application Modules

### 1. PDF Processing

Extracts readable text from uploaded PDF documents and prepares it for semantic search.

The application also provides document information, including page count, character count, and indexed chunks.

### 2. Document Question Answering

Uses RAG to retrieve relevant passages and generate answers based on the uploaded research paper.

Example questions:

- What is the main objective of this research?
- Which methodology did the researchers use?
- What are the major findings?
- What limitations did the authors identify?

### 3. Research Paper Summarization

Generates a short, simplified summary using the extracted abstract or first-page text.

### 4. Flashcard Generation

Creates question-and-answer pairs to support revision and active recall.

### 5. Study Question Generation

Generates short practice questions to help users assess their understanding of the research topic.

## How to Run

1. Click the Open in Colab badge at the top of this README.
2. Connect to a Google Colab runtime.
3. Enable GPU acceleration if available.
4. Run the dependency installation and model initialization cells.
5. Run the final Gradio application section.
6. Open the generated Gradio interface.
7. Upload a text-based research paper in PDF format.
8. Click Read PDF.
9. Explore question answering, summaries, flashcards, and study questions.

A GPU is recommended for faster language model inference.

Use non-confidential documents when testing through a public Gradio sharing link.

## Skills Demonstrated

- Generative AI application development
- Retrieval-Augmented Generation (RAG)
- Natural Language Processing (NLP)
- Semantic search
- Vector embeddings
- Prompt engineering
- Large language model integration
- Document processing
- Interactive application development

## Limitations

- Scanned PDFs without readable text require OCR support.
- Complex tables, equations, and figures may not be extracted accurately.
- Summaries, flashcards, and study questions rely on a limited portion of the first page.
- Retrieving only two passages may omit relevant information.
- Generated responses may contain inaccuracies and should be verified against the original paper.
- Model performance depends on available computing resources.

## Future Improvements

- Support multiple research papers simultaneously.
- Integrate OCR for scanned documents.
- Implement full-document summarization.
- Add passage-level citations and source highlighting.
- Introduce conversational memory.
- Enable downloadable study materials.
- Evaluate retrieval quality and answer accuracy.
- Deploy the application on Hugging Face Spaces.

## Repository Contents

| File | Description |
|------|-------------|
| AI_Research_Paper_Explainer_GenAI.ipynb | Complete project notebook |
| README.md | Project documentation |
| .gitignore | Python file exclusion rules |

## Author

**Rohan Dube**

[GitHub Profile](https://github.com/Knocller)

---

Developed as a Generative AI project exploring document understanding, semantic retrieval, and AI-assisted learning.
