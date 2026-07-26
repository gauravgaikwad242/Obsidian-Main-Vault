# RAG System (My Local AI Document Search)

[[RAG Project Arch]]
## Goal

Build a fully local AI system where:

- User asks a question from Angular UI.
- Spring Boot searches my PDF documents.
- AI answers only using information from those PDFs.
- No internet or cloud AI required.

---

# Technology Stack

|Component|Technology|Responsibility|
|---|---|---|
|UI|Angular|Ask questions, display answers|
|Backend|Spring Boot|Orchestrates the complete flow|
|PDF Reader|Apache PDFBox|Extract text from PDFs|
|Embedding Model|nomic-embed-text (via Ollama)|Converts text into embeddings|
|LLM|Qwen / Llama / Mistral (via Ollama)|Generates final answer|
|Vector Database|Qdrant|Stores embeddings and performs similarity search|

---

# Overall Architecture

```
Angular
    │
    ▼
Spring Boot
    │
    ├── PDFBox
    ├── Ollama
    │      ├── nomic-embed-text
    │      └── Qwen/Llama
    └── Qdrant
```

![[Pasted image 20260725180649.png]]
---

# Phase 1: Indexing PDFs (One-Time Process)

## Step 1

User uploads PDF.

```
Angular
    │
POST /upload
    │
Spring Boot
```

---

## Step 2

Spring Boot extracts text using PDFBox.

```
PDF

↓

Raw Text
```

Example

```
Employee Handbook

Employees receive 20 days annual leave...
```

---

## Step 3

Split text into chunks.

Example

```
Chunk 1
Chunk 2
Chunk 3
...
Chunk 350
```

Each chunk is approximately 300–500 words.

---

## Step 4

Generate embeddings.

**Important:** The PDF is NOT sent to the AI.

Instead, each chunk of text is sent individually.

Spring Boot calls Ollama.

```
POST http://localhost:11434/api/embeddings
```

Example

```
{
    "model":"nomic-embed-text",
    "prompt":"Employees receive 20 days annual leave..."
}
```

Ollama returns

```
[0.124,
0.839,
...
]
```

This is called an **embedding**.

---

## Step 5

Store in Qdrant.

Each record contains:

```
Embedding

Chunk Text

Metadata
```

Metadata example

```
PDF Name

Page Number

Section
```

Repeat this for every chunk of every PDF.

This indexing process only needs to run once (unless the PDF changes).

---

# Phase 2: Answering User Questions

User asks

```
How many annual leave days do employees receive?
```

---

## Step 1

Spring Boot receives the question.

---

## Step 2

Generate embedding for the question.

Same API.

```
POST /api/embeddings
```

Question

↓

Embedding

---

## Step 3

Search Qdrant.

Spring Boot sends the **question embedding**.

Qdrant compares it against stored document embeddings.

Returns

```
Top 5 most similar chunks
```

---

## Step 4

Spring Boot builds the prompt.

Example

```
Answer only using the following context.

Context

Employees receive 20 days annual leave.

Unused leave...

Question

How many leave days?
```

---

## Step 5

Spring Boot calls the LLM.

Example

```
POST /api/generate
```

Model

```
Qwen

or

Llama

or

Mistral
```

The LLM reads the context and generates an answer.

---

# Responsibilities

|Component|Responsibility|
|---|---|
|PDFBox|Extract text|
|Spring Boot|Entire orchestration|
|nomic-embed-text|Generate embeddings|
|Qdrant|Similarity search|
|LLM|Generate answer|
|Angular|User interface|

---

# Important Concept

The LLM **never searches the PDFs**.

It only receives:

```
Question

+

Relevant chunks returned by Qdrant
```

Spring Boot is responsible for retrieving those chunks.

---

# Complete Flow

```
                    INDEXING

PDF
 │
 ▼
Spring Boot
 │
 ▼
PDFBox
 │
 ▼
Extract Text
 │
 ▼
Split into Chunks
 │
 ▼
Each Chunk
 │
 ▼
nomic-embed-text
 │
 ▼
Embedding
 │
 ▼
Qdrant


------------------------------------


                 SEARCH

Question
 │
 ▼
Spring Boot
 │
 ▼
nomic-embed-text
 │
 ▼
Question Embedding
 │
 ▼
Qdrant
 │
 ▼
Top Matching Chunks
 │
 ▼
Prompt
 │
 ▼
LLM
 │
 ▼
Answer
```