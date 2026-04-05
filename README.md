# 🧠 RAG-Based AI Assistant with LLaMA 3.2

This project is a **Retrieval-Augmented Generation (RAG)** system built using a **local LLM (LLaMA 3.2)**. It enables intelligent question-answering over a custom knowledge base using embeddings and vector search.

---

## 🚀 Features

* 🔍 Retrieval-Augmented Generation (RAG)
* 🧠 Local LLM using Ollama (`llama3.2`)
* 📚 Knowledge base ingestion from Markdown files
* ✂️ Smart text chunking using LangChain
* 📦 Vector storage with ChromaDB
* 📊 2D & 3D vector visualization using t-SNE
* 💬 Interactive chatbot UI using Gradio

---

## 🏗️ Tech Stack

* **LLM**: LLaMA 3.2 (via Ollama)
* **Framework**: LangChain
* **Embeddings**: HuggingFace (`all-MiniLM-L6-v2`)
* **Vector DB**: Chroma
* **Visualization**: Plotly + t-SNE
* **UI**: Gradio

---

## 📂 Project Structure

```
.
├── knowledge-base/        # Markdown files (data source)
├── vector_db/             # Persisted vector database
├── main.py                # Core pipeline
├── README.md              # Project documentation
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/sohail9393-dev/RAG.git
cd RAG
```

---

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3️⃣ Run Ollama (Local LLM)

Make sure Ollama is installed and running:

```bash
ollama run llama3.2
```

---

### 4️⃣ Add Knowledge Base

Place your `.md` files inside:

```
knowledge-base/
```

---

### 5️⃣ Run the Project

```bash
python main.py
```

---

## 📊 Vector Visualization

* Uses **t-SNE** to reduce high-dimensional embeddings
* Supports both:

  * 2D visualization
  * 3D visualization

---

## 💬 Chat Interface

The project provides a chatbot interface using Gradio:

```python
gr.ChatInterface(answer_question).launch()
```

---

## 🧠 How It Works

1. Load Markdown documents
2. Split into chunks
3. Generate embeddings
4. Store in Chroma vector DB
5. Retrieve relevant chunks for a query
6. Pass context to LLaMA 3.2 for response generation

---

## 📌 Example Query

```
"Tell me about Pride hospital"
```

---

## ⚠️ Notes

* Ensure Ollama is running locally at:

  ```
  http://localhost:11434
  ```
* First run may take time due to embedding generation

---

## 🔮 Future Improvements

* Add multi-file upload support
* Improve retrieval accuracy
* Deploy as a web app
* Add authentication

---

## 🤝 Contributing

Feel free to fork the repo and submit pull requests!

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 🙌 Acknowledgements

* LangChain
* HuggingFace
* ChromaDB
* Ollama
* Gradio

---

⭐ If you like this project, give it a star!
