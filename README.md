# NutriChat

**NutriChat** is a Retrieval-Augmented Generation (RAG) pipeline that lets users ask questions about a human nutrition textbook and receive contextual, explanatory answers grounded in the textbook's content.

Instead of relying solely on an LLM's pre-trained knowledge, NutriChat retrieves relevant passages from the textbook using semantic similarity and incorporates them into the prompt before generating a response.

> Built as a hands-on exploration of Retrieval-Augmented Generation, semantic search, embeddings, and local LLM inference.

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Purv20/local-rag-pipeline/blob/main/local_rag_pipeline.ipynb)

---

## Overview

NutriChat uses the *Human Nutrition: 2020 Edition* textbook to build a question-answering pipeline.

The project takes a PDF document, extracts and preprocesses its contents, divides the text into smaller chunks, generates vector embeddings, and stores them for retrieval. When a user asks a question, the system searches for semantically relevant passages and passes them to a language model to generate an answer.

## How It Works

The pipeline consists of two main stages:

### 1. Document Processing & Embedding Generation

- **PDF Extraction:** Extract text and page-level metadata from the nutrition textbook using PyMuPDF.
- **Text Preprocessing:** Clean extracted text and split it into sentences using spaCy's sentencizer.
- **Chunking:** Group sentences into manageable chunks to preserve context while keeping them suitable for embedding and LLM input.
- **Embedding Generation:** Convert text chunks into numerical vector representations using `all-mpnet-base-v2`.
- **Storage:** Save text chunks and their embeddings for subsequent retrieval.

### 2. Retrieval & Answer Generation

- **Query Embedding:** Convert the user's query into an embedding using the same embedding model.
- **Semantic Search:** Compare the query embedding against stored embeddings using vector similarity.
- **Context Retrieval:** Retrieve the most relevant text chunks based on similarity scores.
- **Prompt Construction:** Incorporate retrieved passages into a structured prompt.
- **Response Generation:** Use Gemma 2B Instruct to generate an explanatory response based on the retrieved context.

---

## Architecture

```mermaid
flowchart TD
    A[Nutrition Textbook PDF] --> B[Text Extraction]
    B --> C[Text Preprocessing]
    C --> D[Sentence Splitting]
    D --> E[Chunking]
    E --> F[Embedding Generation]
    F --> G[Stored Embeddings]

    H[User Query] --> I[Query Embedding]
    I --> J[Semantic Search]
    G --> J
    J --> K[Retrieve Relevant Chunks]
    K --> L[Prompt Construction]
    H --> L
    L --> M[Gemma 2B Instruct]
    M --> N[Generated Answer]
```

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| PyMuPDF | PDF text extraction |
| spaCy | Sentence segmentation |
| Sentence Transformers | Text and query embeddings |
| `all-mpnet-base-v2` | Embedding model |
| PyTorch | Tensor operations and model inference |
| Hugging Face Transformers | LLM loading, tokenization and generation |
| Gemma 2B Instruct | Context-based answer generation |
| NumPy | Numerical operations |
| Pandas | Text chunk and embedding data management |
| Google Colab | GPU-assisted experimentation |

---

## Models

| Model | Usage |
|---|---|
| `sentence-transformers/all-mpnet-base-v2` | Generates embeddings for textbook chunks and user queries |
| `google/gemma-2b-it` | Generates responses using retrieved textbook context |

---

## Dataset

The project uses the open educational textbook:

**Human Nutrition: 2020 Edition** — University of Hawai‘i at Mānoa

The PDF is automatically downloaded when it is not already available locally.

Source: [Human Nutrition: 2020 Edition](https://pressbooks.oer.hawaii.edu/humannutrition2/)

The document is processed into sentence-based chunks, with embeddings generated and stored for semantic retrieval.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Purv20/local-rag-pipeline.git
cd local-rag-pipeline
```

### 2. Open the Notebook

Open `local_rag_pipeline.ipynb` in Google Colab or Jupyter Notebook.

For GPU-assisted inference, Google Colab with GPU runtime is recommended.

You can also open the notebook directly:

[Open Notebook in Google Colab](https://colab.research.google.com/github/Purv20/local-rag-pipeline/blob/main/local_rag_pipeline.ipynb)

### 3. Run the Notebook

Execute the notebook cells sequentially to:

1. Download and extract the textbook.
2. Preprocess the extracted text.
3. Generate sentence-based chunks.
4. Generate and store embeddings.
5. Load the embedding model and LLM.
6. Perform semantic retrieval.
7. Generate answers using retrieved context.

---

## Example

**Query:**

> What are the macronutrients, and what roles do they play in the human body?

NutriChat embeds the query, retrieves the most relevant passages from the nutrition textbook, and uses the retrieved context to generate an explanatory answer describing the macronutrients and their functions.

Other questions can be asked about topics such as digestion, vitamins, minerals, metabolism, hydration and nutrition-related concepts covered in the textbook.

---

## Key Concepts Explored

- Retrieval-Augmented Generation (RAG)
- Text preprocessing and chunking strategies
- Sentence embeddings
- Semantic search
- Vector similarity and ranking
- Context-aware prompt engineering
- LLM inference using Hugging Face Transformers
- GPU-assisted model inference

---

## Limitations

- Responses depend on the quality and relevance of retrieved passages.
- The system is limited to the information available in the processed textbook.
- Generated answers may still contain inaccuracies and should not be treated as professional medical or dietary advice.
- Model inference performance depends on available hardware.

---

## Future Improvements

- Build an interactive chat interface.
- Support uploading and querying arbitrary PDF documents.
- Improve chunking and retrieval strategies.
- Implement conversation history and multi-turn querying.
- Explore reranking and more advanced retrieval techniques.
- Evaluate answer quality, retrieval relevance and hallucination rates.

---

## Acknowledgements

This project was developed as a learning exercise while exploring the fundamentals of Retrieval-Augmented Generation and local LLM workflows.

The textbook used is *Human Nutrition: 2020 Edition*, an open educational resource from the University of Hawai‘i at Mānoa.

