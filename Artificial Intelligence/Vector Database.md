Unlike relational databases,

it stores vectors.

Purpose

- Store embeddings
- Find semantically similar text

Example

Question

```
How many leave days?
```

Even if the PDF says

```
Employees receive 20 days annual leave.
```

Qdrant recognizes that both have similar meaning.

---

# Similarity Search

The vector database compares:

```
Question Embedding

↓

Document Embeddings
```

It does **not** compare raw text.