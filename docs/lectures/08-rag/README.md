# Tworzenie agentów AI w .NET

## Wykład 08 — RAG i pamięć

> Materiały w przygotowaniu.

## Prezentacja gościa

**Przetwarzanie danych pod RAG** (Minionek)

- Autor: Barbara Gawlik
- Prezentacja: [Minionek — Przetwarzanie danych pod RAG (PDF)](./slides/Minionek_Przetwarzanie_danych_pod_RAG.pdf)

## Demonstracja

### 1. Demonstracja w Ollama

Pobierz modele embeddingów używane w demo:

```bash
ollama pull embeddinggemma
ollama pull bge-m3
```

Sprawdź szczegóły pobranych modeli:

```bash
ollama show embeddinggemma
ollama show bge-m3
```

### 3. Alias do Redis CLI

Dodaj alias, aby uruchamiać `redis-cli` wewnątrz kontenera `redis8`:

```bash
alias redis-cli='docker exec -i redis8 redis-cli'
```

Alias musi być zdefiniowany przed deklaracją funkcji, które go używają, w interaktywnej powłoce Bash. Jeśli demonstracja trafi do skryptu, zastąp alias funkcją:

```bash
redis-cli() {
  docker exec -i redis8 redis-cli "$@"
}
```

### 4. VADD – indeksowanie semantyczne

`VADD` zapisuje wektor pod identyfikatorem elementu w Vector Set. Dodaj budynek A z wektorem ręcznych cech (sale dydaktyczne, laboratoria, cicha nauka, gastronomia, wejście bez schodów):

```bash
redis-cli VADD tupzak:demo:manual:v1 VALUES 5 1 1 1 0 1 A NOQUANT
redis-cli VCARD tupzak:demo:manual:v1
```

`VCARD` zwraca liczbę elementów w zbiorze. Wyszukiwanie podobnych elementów wykonuje `VSIM`.

Aby zindeksować tekst, a nie ręczny wektor, użyj funkcji, która pobiera embedding z `bge-m3` przez Ollamę i wysyła go do Redis:

```bash
vadd() {
  jq -n --arg text "$2" '{
    model: "bge-m3",
    input: $text
  }' |
  curl -fsS http://localhost:11434/api/embed -d @- |
  jq -r --arg id "$1" '
    .embeddings[0] |
    "VADD conversations VALUES \(length) \(map(tostring) | join(" ")) \($id)"
  ' | redis-cli
}

vadd "call:001" "Klient zgłasza opóźnienie dostawy."
vadd "call:002" "Odbiorca nadal czeka na zamówiony towar."
vadd "call:003" "Klient prosi o zmianę danych na fakturze."
```

Funkcja zapisuje wektor w kluczu `conversations`, a nie w kluczu `tupzak:demo:…` z części ręcznej. Pierwszy argument to identyfikator elementu, drugi to tekst do zindeksowania. Funkcja wymaga działającej Ollamy z modelem `bge-m3` oraz aliasu `redis-cli` z punktu 3.

### 5. VSIM – wyszukiwanie semantyczne

`VSIM` zwraca elementy najbardziej podobne do podanego wektora. Najprostszy wariant szuka podobnych do elementu już zapisanego w zbiorze `conversations`:

```bash
redis-cli VSIM conversations ELE "call:001" WITHSCORES COUNT 3
```

Aby wyszukać po znaczeniu zdania, a nie po identyfikatorze, zamień tekst zapytania na embedding tym samym modelem `bge-m3`, którym zindeksowano rozmowy:

```bash
vsim() {
  jq -n --arg text "$1" '{
    model: "bge-m3",
    input: $text
  }' |
  curl -fsS http://localhost:11434/api/embed -d @- |
  jq -r '
    .embeddings[0] |
    "VSIM conversations VALUES \(length) \(map(tostring) | join(" ")) COUNT 3 WITHSCORES"
  ' | redis-cli
}

vsim "Problemy z terminowością przesyłek"
vsim "Zmiana danych rozliczeniowych"
vsim "Klient nie otrzymał zamówienia"
```

### 6. Inspekcja Vector Set

Sprawdź stan zbioru `conversations` poleceniami tylko do odczytu:

```bash
redis-cli VCARD conversations
redis-cli VDIM conversations
redis-cli VINFO conversations
redis-cli VEMB conversations call:001
```

- `VCARD` zwraca liczbę elementów w zbiorze.
- `VDIM` zwraca wymiar wektorów. Dla `bge-m3` powinien to być 1024.
- `VINFO` pokazuje metadane zbioru, w tym liczbę elementów i wymiar.
- `VEMB` zwraca zapisany wektor elementu.

Zapytanie nie musi zawierać tych samych słów co zapisane rozmowy. Wynik pokazuje identyfikatory i wyniki podobieństwa. Porównaj pierwszy wynik z tekstem zapisanym pod danym identyfikatorem. Zwróć uwagę, że zapytanie i zapisane rozmowy muszą używać tego samego modelu.

### 2. Obliczenie embeddingu za pomocą EmbeddingGemma

```bash
curl -s http://localhost:11434/api/embed \
  -d '{
    "model": "embeddinggemma",
    "input": "Klient zgłasza opóźnienie dostawy."
  }' | jq '.embeddings[0] | length'
```

Wynik to długość wektora embeddingu (`768`).
