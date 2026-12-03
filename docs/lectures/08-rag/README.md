# Tworzenie agentów AI w .NET

## Wykład 08 — RAG i pamięć

> Materiały w przygotowaniu.

## Demonstracja

### 1. Demonstracja w Ollama

Pobierz modele embeddingów używane w demo:

```bash
ollama pull embeddinggemma
ollama pull bge-m3
```

### 2. Obliczenie embeddingu za pomocą EmbeddingGemma

```bash
curl -s http://localhost:11434/api/embed \
  -d '{
    "model": "embeddinggemma",
    "input": "Klient zgłasza opóźnienie dostawy."
  }' | jq '.embeddings[0] | length'
```

Wynik to długość wektora embeddingu (`768`).
