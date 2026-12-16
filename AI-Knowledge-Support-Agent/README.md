# AI Knowledge & Support Agent — RAG Retrieval Pipeline Simulation

**Technologies:** n8n · Ollama · nomic-embed-text · JavaScript · Webhooks · Vector Search

A practical prototype demonstrating document ingestion, text chunking, embedding generation and semantic retrieval in a Retrieval-Augmented Generation (RAG) architecture.

This project implements the retrieval part of a RAG pipeline. Generative LLM answer generation is intentionally not connected.

---

# 🇵🇱 Wersja polska

## 1. Cel projektu

Celem projektu było zbudowanie prototypu systemu, który potrafi wyszukiwać odpowiednie informacje w dokumentach firmowych na podstawie pytania użytkownika.

Przykładowo: użytkownik pyta o czas dostawy lub adres do zgłaszania reklamacji. System wyszukuje odpowiedni fragment firmowej bazy wiedzy i zwraca go wraz z informacją o źródle.

Projekt demonstruje podstawowe etapy przetwarzania danych i wyszukiwania semantycznego wykorzystywane w architekturze RAG.

## 2. Architektura i działanie

System składa się z dwóch niezależnych przepływów n8n, które korzystają z tego samego magazynu wektorowego.

### A. Indeksowanie dokumentów

1. **Read/Write Files from Disk** — odczytuje dokument zawierający firmową bazę wiedzy.
2. **Extract from File** — wyodrębnia tekst z pliku.
3. **Recursive Character Text Splitter** — dzieli tekst na mniejsze, częściowo nakładające się fragmenty.
4. **Ollama Embeddings** — przekształca fragmenty tekstu w wektory liczbowe przy użyciu modelu `nomic-embed-text`.
5. **Simple Vector Store** — przechowuje dokumenty i odpowiadające im embeddingi.

### B. Wyszukiwanie informacji

1. **Webhook** — odbiera pytanie użytkownika przez żądanie HTTP POST.
2. **Simple Vector Store** — wyszukuje semantycznie najbardziej pasujący fragment dokumentu.
3. **JavaScript Code** — przygotowuje wynik wyszukiwania, ocenę podobieństwa i informację o źródle.
4. **Respond to Webhook** — zwraca wynik w formacie JSON.

## 3. Konfiguracja

- Rozmiar fragmentu (chunk size): 500 znaków.
- Nakładanie się fragmentów (chunk overlap): 50 znaków.
- Liczba zwracanych wyników: 1.
- Model embeddingów: `nomic-embed-text`.
- Magazyn wektorowy: n8n Simple Vector Store.

Są to ustawienia demonstracyjne, a nie uniwersalne parametry dla każdego wdrożenia.

## 4. Przykładowy test

**Pytanie:** Na jaki adres należy wysłać reklamację?

**Przykładowy odnaleziony fragment:**

> Klient może zgłosić reklamację drogą e-mailową na adres reklamacje@northstar.example.

System zwraca znaleziony fragment tekstu, wynik podobieństwa oraz informację o źródle w odpowiedzi JSON.

## 5. Zastosowane technologie

- n8n — orkiestracja przepływów automatyzacji.
- Ollama — lokalne uruchamianie modeli.
- nomic-embed-text — generowanie embeddingów.
- Simple Vector Store — demonstracyjne przechowywanie wektorów.
- JavaScript — przetwarzanie wyników.
- Webhooks i HTTP POST — komunikacja z przepływem.

## 6. Zakres implementacji

**Zaimplementowano i przetestowano:**
- odczytywanie dokumentów,
- ekstrakcję tekstu,
- dzielenie tekstu na fragmenty,
- generowanie embeddingów,
- przechowywanie wektorów,
- wyszukiwanie semantyczne,
- przyjmowanie pytań przez webhook,
- przetwarzanie wyników w JavaScript,
- zwracanie danych w formacie JSON.

**Nie zaimplementowano:**
- generowania odpowiedzi przez LLM,
- trwałej, produkcyjnej bazy wektorowej,
- uwierzytelniania i kontroli dostępu,
- produkcyjnego monitorowania i pełnej obsługi błędów.

## 7. Ograniczenia i dalszy rozwój

Projekt jest prototypem edukacyjno-technicznym, a nie gotowym systemem obsługi klienta.

Simple Vector Store służy tutaj do demonstracji. Nie zapewnia trwałości danych i gwarancji operacyjnych oczekiwanych od produkcyjnej bazy wektorowej.

W pełnej implementacji RAG odnalezione fragmenty dokumentów zostałyby przekazane do modelu generatywnego razem z pytaniem użytkownika. Model mógłby na tej podstawie przygotować odpowiedź w języku naturalnym.

Obecna wersja koncentruje się na rzeczywiście zaimplementowanej części: indeksowaniu i wyszukiwaniu informacji.

## 8. Czego się nauczyłem

- architektury RAG i jej etapu wyszukiwania,
- przetwarzania i przygotowania dokumentów,
- chunkingu i nakładania się fragmentów,
- embeddingów i podobieństwa semantycznego,
- działania magazynów wektorowych,
- integracji webhooków i przetwarzania JSON,
- orkiestracji procesów AI w n8n,
- lokalnej integracji narzędzi AI.

---

# 🇬🇧 English version

## 1. Project goal

The goal was to build a prototype capable of retrieving relevant information from company documents based on a user's question.

For example, a user asks about delivery times or the email address for submitting a complaint. The system searches the company knowledge base and returns a relevant document fragment together with source information.

The project demonstrates the core document-processing and semantic-retrieval stages used in a RAG architecture.

## 2. Architecture and workflow

The system consists of two independent n8n workflows that use the same vector store.

### A. Document indexing

1. **Read/Write Files from Disk** — reads a company knowledge-base document.
2. **Extract from File** — extracts text from the file.
3. **Recursive Character Text Splitter** — divides the text into smaller, overlapping chunks.
4. **Ollama Embeddings** — converts text chunks into numerical vectors using `nomic-embed-text`.
5. **Simple Vector Store** — stores the documents and their corresponding embeddings.

### B. Information retrieval

1. **Webhook** — receives a user's question through an HTTP POST request.
2. **Simple Vector Store** — performs semantic search to find the most relevant document fragment.
3. **JavaScript Code** — processes the retrieved content, similarity score and source information.
4. **Respond to Webhook** — returns the result as JSON.

## 3. Configuration

- Chunk size: 500 characters.
- Chunk overlap: 50 characters.
- Number of retrieved results: 1.
- Embedding model: `nomic-embed-text`.
- Vector store: n8n Simple Vector Store.

These are demonstration settings, not universal production recommendations.

## 4. Example test

**Question:** What email address should be used to submit a complaint?

**Example retrieved content:**

> Customers can submit a complaint by email to reklamacje@northstar.example.

The system returns the retrieved text, similarity score and source information in a JSON response.

## 5. Technologies

- n8n — workflow orchestration.
- Ollama — local model runtime.
- nomic-embed-text — embedding generation.
- Simple Vector Store — demonstration vector storage.
- JavaScript — retrieval result processing.
- Webhooks and HTTP POST — workflow communication.

## 6. Implementation status

**Implemented and tested:**
- document ingestion,
- text extraction,
- text chunking,
- embedding generation,
- vector storage,
- semantic search,
- webhook-based question input,
- JavaScript result processing,
- structured JSON responses.

**Not implemented:**
- generative LLM answer generation,
- persistent production vector database,
- authentication and access control,
- production-grade monitoring and error handling.

## 7. Limitations and future development

This project is an educational and technical prototype, not a production-ready customer support system.

The n8n Simple Vector Store is used for demonstration purposes. It does not provide the persistence and operational guarantees expected from a production vector database.

In a complete RAG implementation, retrieved document chunks would be passed to a generative LLM together with the original user question. The model could then produce a natural-language answer grounded in the retrieved context.

The current version focuses on the implemented part: document indexing and information retrieval.

## 8. Key learning outcomes

- RAG architecture and retrieval pipelines,
- document ingestion and preprocessing,
- text chunking and overlap,
- embeddings and semantic similarity,
- vector storage and retrieval,
- webhook integrations and JSON processing,
- AI workflow orchestration with n8n,
- local AI tool integration.

---

## Screenshots

Screenshots of the document-indexing workflow, question-retrieval workflow and example JSON response will be added here.