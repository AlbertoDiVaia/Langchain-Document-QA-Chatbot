# Chatbot Q&A su Documenti con LangChain e OpenAI

Questo progetto è un chatbot in grado di rispondere a domande basate sul contenuto di un documento di testo. Utilizza un'architettura RAG (Retrieval-Augmented Generation) con un sistema di ricerca ibrido per trovare le informazioni più pertinenti.

## ✨ Funzionalità Principali

-   **Caricamento Dinamico**: Legge un file di testo (`divcomm.txt`) come fonte di conoscenza.
-   **Creazione di un Indice Vettoriale**: Utilizza FAISS per creare e salvare un indice vettoriale del documento, permettendo ricerche semantiche veloci.
-   **Ricerca Ibrida**: Combina la ricerca semantica (FAISS) con la ricerca basata su parole chiave (BM25) per migliorare l'accuratezza dei risultati.
-   **Integrazione con LLM**: Sfrutta il modello `gpt-4o-mini` di OpenAI per generare risposte naturali basate sul contesto estratto.
-   **Prompt Personalizzato**: Guida il modello a rispondere in modo fedele al documento o a dichiarare di non avere informazioni sufficienti.

## 🛠️ Setup e Installazione

1.  **Clona il Repository**
    ```bash
    git clone [https://github.com/AlbertoDiVaia/Langchain-Document-QA-Chatbot.git](https://github.com/AlbertoDiVaia/Langchain-Document-QA-Chatbot.git)
    cd Langchain-Document-QA-Chatbot
    ```

2.  **Crea un Ambiente Virtuale (Consigliato)**
    ```bash
    python -m venv venv
    source venv/bin/activate  # Su Windows: venv\Scripts\activate
    ```

3.  **Installa le Dipendenze**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configura le Variabili d'Ambiente**
    Crea un file chiamato `.env` nella cartella principale e aggiungi la tua chiave API di OpenAI:
    ```
    OPENAI_API_KEY="sk-..."
    ```

5.  **Prepara il Documento**
    Inserisci il documento di testo `divcomm.txt` nella cartella principale .

## 🚀 Utilizzo

Per avviare il chatbot, esegui lo script `app.py`:

```bash
python app.py
```

Ti verrà chiesto di inserire una domanda. Digita `esci` per terminare il programma.

## 🧠 Come Funziona

Il sistema segue questi passaggi:
1.  **Indicizzazione**: Se non esiste un indice FAISS, il documento `divcomm.txt` viene suddiviso in piccoli "chunk" di testo.
2.  **Embedding**: Ogni chunk viene trasformato in un vettore numerico (embedding) tramite i modelli di OpenAI.
3.  **Archiviazione**: I vettori vengono salvati in un indice FAISS locale per una ricerca rapida.
4.  **Recupero (Retrieval)**: Quando viene posta una domanda, il sistema utilizza sia FAISS che BM25 per trovare i chunk di testo più rilevanti.
5.  **Generazione**: I chunk recuperati vengono inseriti in un prompt insieme alla domanda originale e inviati a `gpt-4o-mini`, che genera una risposta completa.