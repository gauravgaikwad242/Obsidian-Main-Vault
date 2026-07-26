```java
Weights weights = load("llama-3.1.gguf");

LlamaModel model = new LlamaModel(weights);

String answer = model.generate("Explain Java Streams");
```

