# Tworzenie agentów AI w .NET

## Wykład 07 — Embeddings

> Materiały w przygotowaniu.

## Wymagania

Do uruchomienia notebooka [`embedding-csharp-notebook.ipynb`](../../../labs/07-embeddings/src/embedding-csharp-notebook.ipynb) potrzebujesz:

| Wymaganie | Do czego? |
|---|---|
| [.NET SDK 10](https://dotnet.microsoft.com/download) | Kernel .NET (C#). Pakiety Plotly.NET wymagają .NET 10. |
| [Jupyter](https://jupyter.org/) (JupyterLab albo [VS Code](https://code.visualstudio.com/) z rozszerzeniem [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)) | Uruchamianie notebooka `.ipynb`. |
| Kernel [.NET Interactive](https://github.com/dotnet/interactive) | Kernel **.NET (C#)** dla Jupytera. |
| [Ollama](https://ollama.com/) z modelem `embeddinggemma` (ok. 622 MB) | Lokalne embeddingi w sekcjach 8–11. Klucz API nie jest potrzebny. |
| Dostęp do internetu przy pierwszym uruchomieniu | Pobranie pakietów NuGet: `Plotly.NET.CSharp`, `Plotly.NET.Interactive`, `UMAP`. |

### Przygotowanie

1. Zainstaluj Jupytera i kernel .NET (C#):

   ```bash
   uv tool install --python 3.12 jupyterlab --with-executables-from jupyter-core
   dotnet tool install -g Microsoft.dotnet-interactive
   dotnet interactive jupyter install
   jupyter kernelspec list   # powinien pokazać .net-csharp
   ```

   Zamiast `uv` możesz użyć `pip install jupyterlab`. Rozszerzenie Polyglot Notebooks nie jest potrzebne — Microsoft oznaczył je jako przestarzałe.

2. Pobierz model embeddingów:

   ```bash
   ollama pull embeddinggemma
   ```

3. Upewnij się, że Ollama działa w tle (aplikacja Ollama albo `ollama serve` w osobnym terminalu). Możesz to sprawdzić:

   ```bash
   curl http://localhost:11434/api/version
   ```

### Uruchomienie

1. Otwórz notebook w VS Code (rozszerzenie Jupyter) albo w przeglądarce: `jupyter lab`.
2. Wybierz kernel **.NET (C#)**.
3. Uruchamiaj komórki po kolei (**Shift + Enter**) albo wszystkie naraz (**Run All**).

Kolejność komórek ma znaczenie: późniejsze sekcje korzystają ze zmiennych i funkcji zdefiniowanych wcześniej (np. sekcja 11 używa funkcji `CosinusDemo` z sekcji 8).

Sekcje 1–7 działają bez Ollamy. Sekcje 8–11 łączą się z Ollamą pod adresem `http://localhost:11434`.
