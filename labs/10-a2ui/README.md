# Laboratorium – A2UI: od Hello World do Generative UI

**Przedmiot: Agenci .NET**  
**Czas: 90 minut**  
**Technologie: A2UI 1.0, ASP.NET Core Minimal API, Lit, Ollama**

## Cel laboratorium

Zbudujemy aplikację, w której interfejs użytkownika jest opisany deklaratywnie za pomocą komunikatów A2UI. Najpierw przygotujemy komunikaty samodzielnie, a następnie zastąpimy je komunikatami generowanymi przez lokalny model językowy.

Nie będziemy tworzyć własnego renderera ani korzystać z Vite, npm, Node.js czy dodatkowych pakietów NuGet.

| Ćwiczenie | Temat | Czas |
|---|---|---:|
| 01 – Hello World | Deklaratywna struktura interfejsu | 15 min |
| 02 – Hello Binding | Model danych i wiązanie danych | 10 min |
| 03 – Hello Action | Zdarzenia i komunikacja z backendem | 20 min |
| 04 – Hello Form | Formularz i dwukierunkowe wiązanie danych | 15 min |
| 05 – Hello Agent | Generowanie interfejsu za pomocą Ollamy | 30 min |

Ćwiczenia realizujemy kolejno w tym samym projekcie. Każdy etap zawiera komplet zmienianych plików lub dokładną instrukcję modyfikacji.

## Wymagania

- .NET SDK 10 (kod wykorzystuje podstawowe mechanizmy Minimal API, dostępne także w .NET 8).
- Przeglądarka z obsługą modułów JavaScript oraz dostępem do esm.sh.
- Edytor kodu, np. Visual Studio Code, Visual Studio lub Rider.
- Ollama oraz lokalny model Qwen3 (potrzebne w ćwiczeniu 05).

Przed zajęciami warto pobrać model, aby nie poświęcać czasu laboratoryjnego na pobieranie kilku gigabajtów danych:

~~~bash
dotnet --version
ollama pull qwen3:8b
~~~

Na komputerze z ograniczoną pamięcią można wybrać qwen3:4b i zmienić nazwę modelu w ostatnim ćwiczeniu; mniejszy model może jednak częściej generować błędne komunikaty.

## Architektura

Backend przekazuje komunikaty JSON, klient wykorzystuje gotowy procesor komunikatów i renderer. W drugą stronę klient przekazuje zdarzenia użytkownika.

![Architektura A2UI: backend .NET generuje komunikaty A2UI (JSON), frontend z gotowym rendererem wyświetla interfejs, a użytkownik wysyła User Action](images/architecture.svg)


## Komunikacja
~~~mermaid
flowchart LR
    A["ASP.NET Core"] -->|"A2UI JSON"| B["MessageProcessor"]
    B --> C["Lit Renderer"]
    C --> D["Użytkownik"]
    D -->|"Akcja"| B
    B -->|"HTTP POST"| A
    A <-->|"Od ćw. 05"| E["Ollama"]
~~~

A2UI definiuje komunikaty, a HTTP jest naszym wyborem sposobu ich transportu. W laboratorium przesyłamy tablice komunikatów JSON, zamiast strumieniować pojedyncze komunikaty.

---

# 01 – Hello World

## Cel

Wyświetlenie interfejsu przygotowanego przez backend w postaci statycznego JSON-a, bez modelu językowego.

## Krok 1. Utworzenie projektu

~~~bash
dotnet new web -n A2UI.HelloWorld
cd A2UI.HelloWorld
mkdir wwwroot
mkdir Surfaces
~~~

Struktura projektu:

- A2UI.HelloWorld.csproj
- Program.cs
- wwwroot/
  - index.html
- Surfaces/
  - hello.json

## Krok 2. Backend ASP.NET Core

Zastąp zawartość pliku **Program.cs** poniższym kodem:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseDefaultFiles();
app.UseStaticFiles();

app.MapGet("/api/ui", () => Results.File(
    Path.Combine(app.Environment.ContentRootPath,
        "Surfaces", "hello.json"),
    "application/json"));

app.Run();
~~~

Endpoint GET /api/ui udostępnia definicję interfejsu. Middleware plików statycznych udostępnia stronę index.html.

## Krok 3. Definicja interfejsu

Utwórz plik **Surfaces/hello.json**:

~~~json
[
  {
    "version": "1.0",
    "createSurface": {
      "surfaceId": "hello",
      "catalogId": "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json"
    }
  },
  {
    "version": "1.0",
    "updateComponents": {
      "surfaceId": "hello",
      "components": [
        {
          "id": "root",
          "component": "Column",
          "children": ["titleText", "messageText"]
        },
        {
          "id": "titleText",
          "component": "Text",
          "text": "Hello World"
        },
        {
          "id": "messageText",
          "component": "Text",
          "text": "Witaj na laboratorium A2UI!"
        }
      ]
    }
  }
]
~~~

| Element | Znaczenie |
|---|---|
| Surface | Niezależna powierzchnia interfejsu |
| Catalog | Katalog dostępnych komponentów i funkcji |
| createSurface | Utworzenie powierzchni |
| updateComponents | Definicja lub aktualizacja komponentów |
| root | Identyfikator komponentu głównego |
| children | Identyfikatory komponentów podrzędnych |

Definicje tworzą płaską listę; na podstawie referencji renderer odtwarza drzewo.

~~~mermaid
flowchart TD
    R["root: Column"] --> T["titleText: Text"]
    R --> M["messageText: Text"]
~~~

## Krok 4. Gotowy renderer

Utwórz plik **wwwroot/index.html**:

~~~html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>A2UI Lab</title>
</head>
<body>
    <main id="container"></main>

    <script type="module">
        import { A2uiSurface } from
            "https://esm.sh/@a2ui/lit@0.17.1";

        import { MessageProcessor } from
            "https://esm.sh/@a2ui/web_core@0.18.0";

        import { basicCatalog } from
            "https://esm.sh/@a2ui/web_core@0.18.0/catalogs/basic/v1";

        const processor = new MessageProcessor([basicCatalog]);

        processor.onSurfaceCreated(surface => {
            const element = new A2uiSurface();
            element.surface = surface;
            document.getElementById("container").appendChild(element);
        });

        const response = await fetch("/api/ui");
        if (!response.ok)
            throw new Error("HTTP " + response.status);

        const messages = await response.json();

        console.log("Catalog:", basicCatalog.id);
        console.log("Inbound:", messages);
        processor.processMessages(messages);
    </script>
</body>
</html>
~~~

Biblioteka web_core odpowiada za przetwarzanie komunikatów i stan, a Lit za renderowanie. Wersje pakietów są przypięte niezależnie od wersji protokołu. Nie zamieniaj ich automatycznie na najnowsze.

## Krok 5. Uruchomienie

Z głównego katalogu projektu:

~~~bash
dotnet run --urls http://localhost:5000
~~~

Otwórz [http://localhost:5000](http://localhost:5000). Powinny pojawić się dwa teksty:

- Hello World
- Witaj na laboratorium A2UI!

Otwórz również [http://localhost:5000/api/ui](http://localhost:5000/api/ui) i sprawdź komunikaty JSON.

W narzędziach deweloperskich przeglądarki (F12), w zakładce Network, znajdź żądanie GET /api/ui. W konsoli sprawdź identyfikator katalogu.

### Zadanie

Dodaj trzeci komponent Text i umieść jego identyfikator na liście children. Następnie zamień Column na Row. Zmieniaj wyłącznie hello.json i odświeżaj stronę.

**Wniosek:** struktura interfejsu jest generowana z JSON-a, a nie zapisana w HTML.

---

# 02 – Hello Binding

## Cel

Oddzielenie struktury interfejsu od danych. W tym ćwiczeniu zmieniamy wyłącznie plik Surfaces/hello.json.

## Krok 1. Powiązanie komponentu z modelem danych

Właściwość text komponentu Text może zawierać wartość statyczną albo odwołanie do modelu danych.

~~~json
{
  "id": "messageText",
  "component": "Text",
  "text": { "@path": "/greeting" }
}
~~~

Identyfikator messageText identyfikuje komponent. Ścieżka /greeting identyfikuje wartość w modelu danych. Są to dwie niezależne przestrzenie nazw.

## Krok 2. Definicja kompletnego interfejsu

Zastąp zawartość **Surfaces/hello.json**:

~~~json
[
  {
    "version": "1.0",
    "createSurface": {
      "surfaceId": "hello",
      "catalogId": "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json"
    }
  },
  {
    "version": "1.0",
    "updateComponents": {
      "surfaceId": "hello",
      "components": [
        {
          "id": "root",
          "component": "Column",
          "children": ["titleText", "messageText"]
        },
        {
          "id": "titleText",
          "component": "Text",
          "text": "Hello Binding"
        },
        {
          "id": "messageText",
          "component": "Text",
          "text": { "@path": "/greeting" }
        }
      ]
    }
  },
  {
    "version": "1.0",
    "updateDataModel": {
      "surfaceId": "hello",
      "path": "/greeting",
      "value": "Witaj na laboratorium A2UI!"
    }
  }
]
~~~

Po przetworzeniu komunikatów model danych ma postać:

~~~json
{
  "greeting": "Witaj na laboratorium A2UI!"
}
~~~

~~~mermaid
flowchart LR
    M["Data Model: /greeting"] -->|"Data Binding"| T["Text: messageText"]
~~~

## Krok 3. Aktualizacja danych

Dodaj na końcu tablicy (pamiętając o przecinku) kolejny komunikat:

~~~json
{
  "version": "1.0",
  "updateDataModel": {
    "surfaceId": "hello",
    "path": "/greeting",
    "value": "Data Binding działa!"
  }
}
~~~

Odśwież stronę. Powinna pojawić się wartość „Data Binding działa!”.

Wszystkie komunikaty są przetwarzane podczas wczytania strony, więc zobaczymy od razu wartość końcową. W ćwiczeniu 03 będziemy aktualizować model w czasie działania aplikacji.

### Zadanie

Dodaj drugi komponent Text powiązany z /greeting. Sprawdź, czy obydwa komponenty wyświetlają tę samą, zaktualizowaną wartość.

**Wniosek:** aktualizacja modelu danych nie wymaga ponownego definiowania komponentów.

---

# 03 – Hello Action

## Cel

Obsługa zdarzenia użytkownika po stronie ASP.NET Core i aktualizacja interfejsu bez przeładowania strony.

Zbudujemy licznik kliknięć.

## Krok 1. Interfejs

Zastąp zawartość pliku **Surfaces/hello.json**:

~~~json
[
  {
    "version": "1.0",
    "createSurface": {
      "surfaceId": "hello",
      "catalogId": "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json"
    }
  },
  {
    "version": "1.0",
    "updateComponents": {
      "surfaceId": "hello",
      "components": [
        {
          "id": "root",
          "component": "Column",
          "children": ["titleText", "messageText", "incrementButton"]
        },
        {
          "id": "titleText",
          "component": "Text",
          "text": "Hello Action"
        },
        {
          "id": "messageText",
          "component": "Text",
          "text": { "@path": "/counterLabel" }
        },
        {
          "id": "incrementButton",
          "component": "Button",
          "child": "buttonLabel",
          "action": {
            "event": {
              "name": "increment",
              "context": {}
            }
          }
        },
        {
          "id": "buttonLabel",
          "component": "Text",
          "text": "Kliknij mnie"
        }
      ]
    }
  },
  {
    "version": "1.0",
    "updateDataModel": {
      "surfaceId": "hello",
      "path": "/counterLabel",
      "value": "Naciśnij przycisk."
    }
  }
]
~~~

A2UI deklaruje nazwę zdarzenia increment. Nie definiuje sposobu jego obsługi.

## Krok 2. Backend

Zastąp **Program.cs**:

~~~csharp
using System.Text.Json;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

int counter = 0;

app.UseDefaultFiles();
app.UseStaticFiles();

app.MapGet("/api/ui", () => Results.File(
    Path.Combine(app.Environment.ContentRootPath,
        "Surfaces", "hello.json"),
    "application/json"));

app.MapPost("/api/action", (JsonElement request) =>
{
    if (!request.TryGetProperty("action", out var action) ||
        action.GetProperty("name").GetString() != "increment" ||
        action.GetProperty("surfaceId").GetString() != "hello")
        return Results.BadRequest();

    var count = Interlocked.Increment(ref counter);

    return Results.Ok(new[]
    {
        new
        {
            version = "1.0",
            updateDataModel = new
            {
                surfaceId = "hello",
                path = "/counterLabel",
                value = $"Liczba kliknięć: {count}"
            }
        }
    });
});

app.Run();
~~~

Licznik jest celowo współdzielony w procesie serwera. Odświeżenie przeglądarki nie zeruje licznika — początkowy tekst pochodzi z pliku JSON, a kolejne kliknięcie pokaże aktualną wartość serwera. W aplikacji wieloużytkownikowej należałoby izolować stan.

## Krok 3. Klient

W pliku **wwwroot/index.html** zastąp deklarację procesora z ćwiczenia 01:

~~~javascript
const processor = new MessageProcessor([basicCatalog]);
~~~

następującym kodem:

~~~javascript
const processor = new MessageProcessor(
    [basicCatalog],
    undefined,
    {
        unifiedOutbound: true,
        outboundListener: sendAction
    }
);

async function sendAction(message) {
    console.log("Outbound:", message);

    // Inne komunikaty, np. błędy renderera, pozostają w konsoli.
    if (!message.action) return;

    try {
        const response = await fetch("/api/action", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(message)
        });

        if (!response.ok)
            throw new Error("HTTP " + response.status);

        const messages = await response.json();
        console.log("Inbound:", messages);
        processor.processMessages(messages);
    } catch (error) {
        console.error("Action failed:", error);
    }
}
~~~

Pozostała część index.html jest bez zmian. Klient nie zna nazwy increment ani logiki licznika.

## Krok 4. Uruchomienie i analiza komunikacji

Zatrzymaj poprzedni proces (Ctrl+C), uruchom ponownie dotnet run na porcie 5000 i odśwież stronę. Kliknij przycisk kilka razy.

~~~mermaid
sequenceDiagram
    participant U as Użytkownik
    participant R as Renderer
    participant B as Backend
    U->>R: Kliknięcie
    R->>B: POST /api/action
    B->>B: Zwiększenie licznika
    B-->>R: updateDataModel
    R-->>U: Nowa wartość licznika
~~~

Przykładowy komunikat wychodzący (czas zdarzenia będzie inny):

~~~json
{
  "version": "1.0",
  "action": {
    "name": "increment",
    "surfaceId": "hello",
    "sourceComponentId": "incrementButton",
    "timestamp": "2026-12-17T10:00:00Z",
    "context": {}
  }
}
~~~

Przykładowa odpowiedź:

~~~json
[
  {
    "version": "1.0",
    "updateDataModel": {
      "surfaceId": "hello",
      "path": "/counterLabel",
      "value": "Liczba kliknięć: 1"
    }
  }
]
~~~

W zakładce Network znajdź żądanie POST /api/action, sprawdź jego treść oraz odpowiedź.

### Zadanie

Dodaj przyciski Zmniejsz i Resetuj oraz obsłuż akcje decrement i reset w backendzie. Nie zmieniaj JavaScript.

**Wniosek:** odpowiedzialność za operacje biznesowe pozostaje w backendzie, a klient jedynie przekazuje zdarzenia i renderuje komunikaty.

---

# 04 – Hello Form

## Cel

Dwukierunkowe wiązanie danych i przekazywanie wartości formularza w kontekście zdarzenia.

## Krok 1. Interfejs

Zastąp **Surfaces/hello.json** poniższą definicją. Zachowaj ten plik do ćwiczenia 05.

~~~json
[
  {
    "version": "1.0",
    "createSurface": {
      "surfaceId": "hello",
      "catalogId": "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json"
    }
  },
  {
    "version": "1.0",
    "updateComponents": {
      "surfaceId": "hello",
      "components": [
        {
          "id": "root",
          "component": "Column",
          "children": [
            "titleText", "firstNameInput", "lastNameInput",
            "submitButton", "resultText"
          ]
        },
        {
          "id": "titleText",
          "component": "Text",
          "text": "Hello Form"
        },
        {
          "id": "firstNameInput",
          "component": "TextField",
          "label": "Imię",
          "variant": "shortText",
          "value": { "@path": "/user/firstName" }
        },
        {
          "id": "lastNameInput",
          "component": "TextField",
          "label": "Nazwisko",
          "variant": "shortText",
          "value": { "@path": "/user/lastName" }
        },
        {
          "id": "submitButton",
          "component": "Button",
          "child": "submitLabel",
          "action": {
            "event": {
              "name": "submitForm",
              "context": {
                "firstName": { "@path": "/user/firstName" },
                "lastName": { "@path": "/user/lastName" }
              }
            }
          }
        },
        {
          "id": "submitLabel",
          "component": "Text",
          "text": "Przywitaj"
        },
        {
          "id": "resultText",
          "component": "Text",
          "text": { "@path": "/result" }
        }
      ]
    }
  },
  {
    "version": "1.0",
    "updateDataModel": {
      "surfaceId": "hello",
      "path": "/user",
      "value": {
        "firstName": "",
        "lastName": ""
      }
    }
  },
  {
    "version": "1.0",
    "updateDataModel": {
      "surfaceId": "hello",
      "path": "/result",
      "value": "Wprowadź swoje dane."
    }
  }
]
~~~

## Krok 2. Backend

Zastąp **Program.cs**:

~~~csharp
using System.Text.Json;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseDefaultFiles();
app.UseStaticFiles();

app.MapGet("/api/ui", () => Results.File(
    Path.Combine(app.Environment.ContentRootPath,
        "Surfaces", "hello.json"),
    "application/json"));

app.MapPost("/api/action", (JsonElement request) =>
{
    if (!request.TryGetProperty("action", out var action) ||
        action.GetProperty("name").GetString() != "submitForm" ||
        action.GetProperty("surfaceId").GetString() != "hello")
        return Results.BadRequest();

    var context = action.GetProperty("context");
    var firstName = context.GetProperty("firstName").GetString()?.Trim();
    var lastName = context.GetProperty("lastName").GetString()?.Trim();

    var result = string.IsNullOrWhiteSpace(firstName) ||
                 string.IsNullOrWhiteSpace(lastName)
        ? "Uzupełnij wszystkie pola."
        : $"Witaj, {firstName} {lastName}!";

    return Results.Ok(new[]
    {
        new
        {
            version = "1.0",
            updateDataModel = new
            {
                surfaceId = "hello",
                path = "/result",
                value = result
            }
        }
    });
});

app.Run();
~~~

Plik index.html pozostaje bez zmian względem ćwiczenia 03.

## Krok 3. Uruchomienie

Uruchom ponownie backend. Wpisz Jan oraz Kowalski. Kliknij Przywitaj.

Oczekiwany wynik: „Witaj, Jan Kowalski!”.

Sprawdź także działanie przy pustym polu. Oczekiwany wynik: „Uzupełnij wszystkie pola.”.

## Krok 4. Analiza Action Context

TextField zapisuje wartość bezpośrednio w lokalnym modelu danych. W tym przykładzie nie wykonujemy żądania HTTP dla każdego znaku.

~~~mermaid
flowchart LR
    F["TextField"] <-->|"Two-way binding"| M["Data Model"]
    M -->|"Rozwiązanie @path przy kliknięciu"| C["Action Context"]
    C --> B["Backend"]
~~~

Po kliknięciu przycisku w żądaniu przekazane zostaną już wartości, a nie ścieżki:

~~~json
{
  "version": "1.0",
  "action": {
    "surfaceId": "hello",
    "sourceComponentId": "submitButton",
    "name": "submitForm",
    "timestamp": "2026-12-17T10:00:00Z",
    "context": {
      "firstName": "Jan",
      "lastName": "Kowalski"
    }
  }
}
~~~

Backend zwraca updateDataModel dla ścieżki /result.

### Zadanie

1. Dodaj pole adresu e-mail i przekaż jego wartość w kontekście akcji.
2. Dodaj osobny komponent Text związany z /user/firstName. Sprawdź, czy aktualizuje się w trakcie wpisywania imienia.
3. Dodaj przycisk czyszczenia formularza; backend powinien odesłać aktualizację modelu danych.

Nie zmieniaj JavaScript.

**Wniosek:** ten sam mechanizm transportu obsługuje różne formularze. Nie potrzebujemy osobnego frontendu dla każdej operacji.

---

# 05 – Hello Agent (Ollama)

## Cel

Generowanie struktury interfejsu za pomocą lokalnego modelu językowego. Użytkownik opisuje potrzebny formularz, a model przygotowuje komunikaty A2UI.

Na tym etapie rezygnujemy z frameworka agentowego. Do integracji z Ollamą wystarczy HttpClient. Ściśle rzecz biorąc, jest to generator interfejsów oparty na LLM, bez autonomicznego planowania i narzędzi.

## Krok 1. Przygotowanie Ollamy

Jeżeli model nie został wcześniej pobrany:

~~~bash
ollama pull qwen3:8b
~~~

Jeżeli usługa Ollama nie działa, uruchom ją w osobnym terminalu:

~~~bash
ollama serve
~~~

Sprawdź dostępność API:

~~~bash
curl http://localhost:11434/api/tags
~~~

W drugiej konsoli uruchomimy aplikację .NET.

## Krok 2. Przykład referencyjny

Pozostaw plik Surfaces/hello.json z ćwiczenia 04. Przekażemy jego treść modelowi w instrukcji systemowej jako przykład poprawnej struktury komunikatów (few-shot prompting).

W trybie JSON Ollama ma zwrócić obiekt z właściwością messages, która zawiera tablicę komunikatów. Backend zwróci klientowi samą tablicę.

## Krok 3. Backend

Zastąp **Program.cs**:

~~~csharp
using System.Text.Json;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseDefaultFiles();
app.UseStaticFiles();

var http = new HttpClient
{
    BaseAddress = new Uri("http://localhost:11434"),
    Timeout = TimeSpan.FromMinutes(5)
};

var example = File.ReadAllText(Path.Combine(
    app.Environment.ContentRootPath, "Surfaces", "hello.json"));

var instructions = $"""
    You generate A2UI 1.0 forms.
    Return only a JSON object with a "messages" array.
    Copy the message structure and catalogId from the reference.
    Use only Column, Row, Text, TextField and Button.
    Use surfaceId "hello" and root component id "root".
    All component ids must be unique and references must exist.
    Initialize every TextField binding in the data model.
    Use @path for bindings. Use only text values for inputs.
    Every submit button must emit action.event.name "submitForm"
    with context containing the current input values.
    Include a Text component bound to /result and initialize /result.
    Do not generate HTML, JavaScript, URLs, functions or @call.
    Use labels in the user's language.

    Reference example:
    {example}
    """;

app.MapPost("/api/generate", async (
    GenerateRequest request, CancellationToken ct) =>
{
    if (string.IsNullOrWhiteSpace(request.Prompt))
        return Results.BadRequest("Podaj polecenie.");

    try
    {
        using var response = await http.PostAsJsonAsync("/api/chat",
            new
            {
                model = "qwen3:8b",
                stream = false,
                think = false,
                format = "json",
                options = new { temperature = 0 },
                messages = new[]
                {
                    new { role = "system", content = instructions },
                    new { role = "user", content = request.Prompt }
                }
            }, ct);

        if (!response.IsSuccessStatusCode)
            return Results.Problem("Błąd API Ollama.", statusCode: 502);

        var result = await response.Content
            .ReadFromJsonAsync<JsonElement>(cancellationToken: ct);

        var content = result.GetProperty("message")
            .GetProperty("content").GetString();

        if (string.IsNullOrWhiteSpace(content))
            return Results.Problem("Pusta odpowiedź modelu.", statusCode: 502);

        using var document = JsonDocument.Parse(content);
        if (document.RootElement.ValueKind != JsonValueKind.Object ||
            !document.RootElement.TryGetProperty("messages", out var messages) ||
            messages.ValueKind != JsonValueKind.Array ||
            messages.GetArrayLength() == 0)
            return Results.Problem("Oczekiwano tablicy messages.", statusCode: 502);

        return Results.Ok(messages.Clone());
    }
    catch (JsonException)
    {
        return Results.Problem("Niepoprawny JSON modelu.", statusCode: 502);
    }
    catch (HttpRequestException)
    {
        return Results.Problem("Nie można połączyć się z Ollamą.", statusCode: 502);
    }
    catch (TaskCanceledException) when (!ct.IsCancellationRequested)
    {
        return Results.Problem("Przekroczono czas generowania.", statusCode: 504);
    }
});

// Jedna znana akcja demonstracyjna, bez wykonywania realnych operacji.
app.MapPost("/api/action", (JsonElement request) =>
{
    if (request.ValueKind != JsonValueKind.Object ||
        !request.TryGetProperty("action", out var action) ||
        action.ValueKind != JsonValueKind.Object ||
        !action.TryGetProperty("name", out var name) ||
        name.ValueKind != JsonValueKind.String ||
        name.GetString() != "submitForm" ||
        !action.TryGetProperty("surfaceId", out var surfaceId) ||
        surfaceId.ValueKind != JsonValueKind.String ||
        surfaceId.GetString() != "hello" ||
        !action.TryGetProperty("context", out var context) ||
        context.ValueKind != JsonValueKind.Object)
        return Results.BadRequest("Nieobsługiwana akcja.");

    // W laboratorium używamy wyłącznie fikcyjnych danych.
    Console.WriteLine(context.GetRawText());

    return Results.Ok(new[]
    {
        new
        {
            version = "1.0",
            updateDataModel = new
            {
                surfaceId = "hello",
                path = "/result",
                value = "Odebrano dane formularza (tryb demonstracyjny)."
            }
        }
    });
});

app.Run();

record GenerateRequest(string Prompt);
~~~

Tryb format: json kontroluje format odpowiedzi Ollamy, ale sam w sobie nie zapewnia zgodności z protokołem A2UI. Przykład sprawdza jedynie składnię JSON i istnienie niepustej tablicy messages. Nie jest pełną walidacją schematów ani katalogu.

## Krok 4. Klient

Zastąp plik **wwwroot/index.html**:

~~~html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Hello Agent</title>
</head>
<body>
    <h1>Hello Agent</h1>
    <label for="prompt">Opisz interfejs:</label>
    <textarea id="prompt" rows="4" cols="60"></textarea>
    <button id="generate">Generuj</button>
    <p id="status" role="status"></p>
    <hr>
    <main id="container"></main>

    <script type="module">
        import { A2uiSurface } from
            "https://esm.sh/@a2ui/lit@0.17.1";

        import { MessageProcessor } from
            "https://esm.sh/@a2ui/web_core@0.18.0";

        import { basicCatalog } from
            "https://esm.sh/@a2ui/web_core@0.18.0/catalogs/basic/v1";

        const container = document.getElementById("container");
        const status = document.getElementById("status");
        const generate = document.getElementById("generate");

        function createProcessor() {
            const processor = new MessageProcessor(
                [basicCatalog], undefined, {
                    unifiedOutbound: true,
                    outboundListener: async message => {
                        console.log("Outbound:", message);
                        if (!message.action) return;

                        try {
                            const response = await fetch("/api/action", {
                                method: "POST",
                                headers: { "Content-Type": "application/json" },
                                body: JSON.stringify(message)
                            });

                            if (!response.ok)
                                throw new Error("HTTP " + response.status);

                            const messages = await response.json();
                            console.log("Inbound:", messages);
                            processor.processMessages(messages);
                        } catch (error) {
                            status.textContent = error.message;
                        }
                    }
                }
            );

            processor.onSurfaceCreated(surface => {
                const element = new A2uiSurface();
                element.surface = surface;
                container.appendChild(element);
            });

            return processor;
        }

        generate.onclick = async () => {
            const prompt = document.getElementById("prompt").value.trim();
            if (!prompt) {
                status.textContent = "Wprowadź polecenie.";
                return;
            }

            generate.disabled = true;
            status.textContent = "Generowanie interfejsu…";
            container.replaceChildren();

            try {
                const response = await fetch("/api/generate", {
                    method: "POST",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify({ prompt })
                });

                if (!response.ok)
                    throw new Error(await response.text());

                const messages = await response.json();
                console.log("Generated A2UI:", messages);
                const processor = createProcessor();
                processor.processMessages(messages);
                status.textContent = "";
            } catch (error) {
                status.textContent = "Błąd: " + error.message;
            } finally {
                generate.disabled = false;
            }
        };
    </script>
</body>
</html>
~~~

Przy każdym generowaniu tworzymy nową instancję procesora, aby nowa powierzchnia o identyfikatorze hello nie kolidowała z poprzednią. Statyczny HTML zawiera wyłącznie pole polecenia, przycisk Generuj, status i kontener. Właściwy formularz generuje LLM.

## Krok 5. Uruchomienie i eksperymenty

~~~bash
dotnet run --urls http://localhost:5000
~~~

Otwórz [http://localhost:5000](http://localhost:5000) i przetestuj kolejno polecenia:

- Przygotuj formularz rezerwacji sali. Uwzględnij nazwę sali, datę, godzinę i nazwisko organizatora.
- Przygotuj formularz zgłoszenia awarii urządzenia. Uwzględnij nazwę urządzenia i opis awarii.
- Przygotuj formularz wyszukiwania adresu. Uwzględnij ulicę, numer budynku i numer lokalu.

Model dysponuje tylko polami tekstowymi, więc daty i godziny będą wprowadzane jako tekst. Formularze są demonstracyjne — nie dokonują realnych rezerwacji, zgłoszeń ani wyszukiwań.

Porównaj wygenerowane interfejsy i ich JSON w konsoli. Wypełnij jeden z formularzy testowymi danymi i zatwierdź. Jeśli model zastosował podaną konwencję, backend odbierze kontekst i zwróci potwierdzenie.

### Zadanie

1. Wygeneruj trzy różne interfejsy bez zmiany kodu.
2. Sprawdź, czy model używa właściwego katalogu, wersji protokołu i istniejących referencji.
3. Usuń przykład referencyjny z instrukcji i porównaj odsetek poprawnych generacji dla tych samych trzech poleceń.
4. Przywróć przykład i dodaj do instrukcji komponent CheckBox, korzystając z oficjalnego katalogu. Wygeneruj formularz wykorzystujący ten komponent.

### Zadanie dodatkowe

Dodaj walidację pełnego schematu protokołu oraz schematu katalogu przed przekazaniem komunikatów do renderera. Rozważ Structured Outputs Ollamy jako kolejny krok. Sprawdź również semantykę referencji, unikalność identyfikatorów i zgodność akcji z listą dozwolonych operacji.

**Wniosek:** źródło struktury UI zmieniło się z pliku JSON na model językowy, ale renderer i mechanizm wiązania danych pozostają takie same.

---

# Podsumowanie laboratorium

| Mechanizm | 01 | 02 | 03 | 04 | 05 |
|---|:---:|:---:|:---:|:---:|:---:|
| Deklaratywne UI | ✓ | ✓ | ✓ | ✓ | ✓ |
| Data Binding | – | ✓ | ✓ | ✓ | ✓ |
| User Actions | – | – | ✓ | ✓ | ✓ |
| Two-way Binding | – | – | – | ✓ | ✓ |
| Action Context | – | – | – | ✓ | ✓ |
| Generowanie UI przez LLM | – | – | – | – | ✓ |

## Kryteria ukończenia

Student potrafi:

- wyświetlić własną definicję A2UI przy użyciu gotowego renderera;
- zmienić dane niezależnie od struktury komponentów;
- obsłużyć zdarzenie po stronie ASP.NET Core;
- przesłać wartości formularza w kontekście akcji;
- wygenerować co najmniej trzy interfejsy na podstawie różnych poleceń i zidentyfikować ewentualne błędy modelu.

Do demonstracji wystarczy działający projekt, przykładowe komunikaty JSON z konsoli i jeden zrzut lub pokaz wygenerowanego formularza.

## Rozwiązywanie problemów

| Objaw | Co sprawdzić |
|---|---|
| Błąd 404 modułów JS | Wersję i ścieżkę importu. W szczególności web_core ma wersję 0.18.0, a nie 0.17.1. Sprawdź dostępność esm.sh. |
| Błąd katalogu | Porównaj catalogId w JSON z basicCatalog.id wypisanym w konsoli. Nie mieszaj katalogów A2UI 0.9 i 1.0. |
| Pusta strona | Sprawdź F12 → Console, odpowiedź GET /api/ui, identyfikator root i referencje children. |
| Brak reakcji na kliknięcie | Sprawdź komunikat Outbound w konsoli, konfigurację outboundListener oraz POST /api/action. |
| Backend zwraca 400 | Porównaj nazwę akcji, surfaceId i kontekst z kodem endpointu. |
| Błąd połączenia z Ollamą | Sprawdź /api/tags, uruchomienie usługi i nazwę pobranego modelu. |
| Model zwraca błędny interfejs | Sprawdź JSON w konsoli, wersję, katalog, referencje oraz ścieżki wiązań. Ponów generowanie lub doprecyzuj instrukcję. |

## Zastosowania po laboratorium

Kolejnym krokiem może być dołączenie narzędzi MCP do agenta, np. TupŻak lub symulatora Shelly Lab. Agent pobiera dane z narzędzi, generuje interfejs, odbiera zdarzenie i aktualizuje UI. Integracja z MCP nie jest wymagana w tym laboratorium.


## Materiały

- [A2UI – dokumentacja](https://a2ui.org/)
- [A2UI – komunikaty](https://a2ui.org/concepts/messages/)
- [A2UI – model danych i Data Binding](https://a2ui.org/concepts/data-binding/)
- [A2UI – akcje i funkcje](https://a2ui.org/concepts/actions-and-functions/)
- [A2UI 1.0 – Basic Catalog](https://a2ui.org/specification/v1.0-basic-catalog-implementation-guide/)
- [A2UI – integracja klienta](https://a2ui.org/guides/client-setup/)
- [A2UI – pakiet Lit](https://www.npmjs.com/package/@a2ui/lit/v/0.17.1)
- [A2UI – pakiet web_core](https://www.npmjs.com/package/@a2ui/web_core/v/0.18.0)
- [Ollama – Chat API](https://docs.ollama.com/api/chat)
- [Ollama – Structured Outputs](https://docs.ollama.com/capabilities/structured-outputs)
