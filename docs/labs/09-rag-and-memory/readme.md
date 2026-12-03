# Tworzenie agentów AI w .NET

## Laboratorium 09 — RAG

### Skąd agent bierze wiedzę?

---

**Marcin Sulecki**  
marcin.sulecki@pw.edu.pl

## Zadanie: wyszukiwarka rozmów z klientami

Firma zapisuje transkrypcje rozmów telefonicznych. Każda rozmowa jest powiązana z numerem telefonu, a jeden klient może mieć kilka numerów.

Przygotuj aplikację, która pozwala wyszukiwać informacje w rozmowach i ustalać, jakiego klienta dotyczą.

### Dane wejściowe

- plik z klientami;
- plik z numerami telefonów przypisanymi do klientów;
- plik z identyfikatorami, datami i numerami telefonów rozmów;
- osobne pliki z transkrypcjami.

Przykładowe pliki zostaną udostępnione przed laboratorium.

### Etap 1 — wyszukiwanie rozmów

1. Wczytaj dane i przygotuj transkrypcje do wyszukiwania.
2. Umożliw wyszukiwanie rozmów według ich treści.
3. Dla każdego wyniku wyświetl fragment transkrypcji, identyfikator i datę rozmowy oraz nazwę klienta.
4. Uwzględnij różne formaty numerów telefonu i obsłuż rozmowę, której numer nie jest przypisany do klienta.

### Etap 2 — odpowiedź na pytanie

Na podstawie wyszukanych rozmów wygeneruj odpowiedź na pytanie użytkownika. Wskaż źródła i obsłuż sytuację, gdy w znalezionych rozmowach brakuje potrzebnych informacji.

**Przykład:** „Który klient zgłaszał opóźnienie dostawy i co odpowiedział mu konsultant?”

### Etap 3 — filtrowanie (opcjonalny, dla chętnych)

Dodaj możliwość ograniczenia wyszukiwania do:

- wskazanego numeru klienta;
- wskazanego numeru telefonu.

Sprawdź, czy wyszukiwanie po numerze klienta obejmuje rozmowy ze wszystkich przypisanych mu numerów telefonu.

### Wymagania techniczne

Możesz użyć dowolnego języka, modelu i bazy, np. Redis, Qdrant, PostgreSQL z pgvector lub Meilisearch. Sposób podziału transkrypcji i wyszukiwania wybierz samodzielnie.

### Testy

Przetestuj rozwiązanie dla kilku pytań, w tym:

- pytania, na które w danych nie ma odpowiedzi;
- rozmowę z numeru nieprzypisanego do klienta.
