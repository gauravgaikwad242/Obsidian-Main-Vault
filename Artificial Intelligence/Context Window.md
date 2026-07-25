# Context Window

The maximum number of tokens the model can process in one request.

Example

```
128,000 tokens
```

If more information is sent, it won't fit.

# Why RAG Exists

50 PDFs may contain millions of tokens.

The LLM cannot read them all.

Instead,

Qdrant retrieves only the few relevant chunks.

Only those chunks become part of the context.