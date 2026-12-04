## Zagadnienia na kolokwium
1. Kim jest agent? (agent AI, autonomia, cel, pętla: obserwacja → decyzja → działanie, LLM vs agent)
2. Modele i prompting (LLM, rodzaje modeli: lokalne i chmurowe, temperatura, prompt, zero-shot / one-shot / few-shot, structured output, walidacja)
3. Tool calling (function invocation, wybór narzędzia, opisy narzędzi, sekwencje wywołań, bezpieczeństwo i kontrola działań, Code Execution)
4. MCP (tools, resources, prompts, host / client / server, transport, MCP Inspector)
5. Skills (SKILL.md, progressive disclosure, skill a narzędzie, skill a MCP prompt)
6. Code execution (code generation, code execution, sandboxing, iteracyjne poprawianie kodu)
7. Embeddings (wektory, embeddingi, podobieństwo cosinusowe, wyszukiwanie semantyczne)
8. RAG (retrieval-augmented generation, wyszukiwanie wektorowe, przygotowanie danych, chunking, normalizacja, fakty)
9. Multi-agent (architektura agentów, wzorce współpracy: sekwencja, praca równoległa, koordynator; komunikacja między agentami)

## Przykładowe pytanie inżynierskie

**Sytuacja.** Zespół buduje wyszukiwarkę rozmów z klientami (RAG). Transkrypcje są dzielone na fragmenty, zapisywane jako embeddingi i wyszukiwane po podobieństwie. Konsultant pyta: „Który klient zgłaszał opóźnienie dostawy?”. System zwraca odpowiedź: „Klient z rozmowy R005 zgłaszał opóźnienie dostawy”. Po sprawdzeniu okazuje się, że w rozmowie R005 klient pyta wyłącznie o zmianę danych na fakturze, a opóźnienie pojawia się w innej rozmowie, której system nie zwrócił.

**Pytanie.** Który krok najskuteczniej ogranicza takie błędy?

- A. Zwiększyć temperaturę modelu, aby odpowiedzi były bardziej zróżnicowane.
- B. Ograniczyć wyszukiwanie do jednego wyniku i nie pokazywać źródeł użytkownikowi.
- C. Sprawdzić, jakie fragmenty trafiły do kontekstu, poprawić podział transkrypcji na fragmenty i wymagać, aby odpowiedź wskazywała źródła, na których się opiera.
- D. Zamienić model na większy, ponieważ większy model nie zgaduje odpowiedzi.

**Poprawna odpowiedź:** C.

## Przykładowe pytanie inżynierskie 2

**Sytuacja.** Zespół buduje agenta, który ma analizować plik CSV z zamówieniami. Użytkownicy zadają pytania, których nikt nie przewidział z góry: średnia wartość zamówienia, średnia krocząca z 7 dni, wykres sprzedaży, wyszukanie nietypowych wartości. Nie da się przygotować osobnej funkcji na każde z nich.

**Pytanie.** Który mechanizm najlepiej pasuje do tego wymagania?

- A. Tool Calling z osobną funkcją C# dla każdego możliwego pytania.
- B. MCP Resource udostępniający plik CSV jako zasób tylko do odczytu.
- C. MCP Prompt z szablonem pytania i argumentami.
- D. Code Execution: model generuje kod Pythona, który aplikacja uruchamia w kontrolowanym środowisku.

**Poprawna odpowiedź:** D.

## Przykładowe pytanie inżynierskie 3 (Shelly)

**Sytuacja.** Firma zbiera w systemie kilkaset zgłoszeń serwisowych dotyczących gniazdek Shelly. Użytkownicy opisują problemy różnymi słowami: „lampka miga”, „gniazdko grzeje się”, „po włączeniu wyłącza się sama”. Zespół buduje agenta, który na pytanie „Co zrobić, gdy gniazdko się nagrzewa?” ma odpowiedzieć na podstawie podobnych zgłoszeń i wskazać, z których zgłoszeń korzysta.

**Pytanie.** Jaki mechanizm powinien zastosować inżynier?

- A. Skill z procedurą obsługi zgłoszeń zapisaną w pliku `SKILL.md`.
- B. RAG: embeddingi zgłoszeń, wyszukiwanie najbardziej podobnych fragmentów i generowanie odpowiedzi ze wskazaniem źródeł.
- C. Tool Calling z funkcją `SearchReports`, która filtruje zgłoszenia po dokładnym słowie kluczowym.
- D. Samo wyszukiwanie embeddingowe po podobieństwie cosinusowym, bez generowania odpowiedzi.

**Poprawna odpowiedź:** B.
