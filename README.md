# RAG Implementation from Scratch

A complete implementation of Retrieval-Augmented Generation (RAG) from scratch using Python. This project demonstrates how to build a RAG system that combines document retrieval with language model generation for enhanced question answering.

## 🚀 Features

- **Cosine Similarity Search**: Implements TF-IDF based document retrieval using cosine similarity
- **Custom Document Corpus**: Pre-defined collection of activity recommendations
- **Local LLM Integration**: Connects with Ollama for local language model inference
- **Interactive Query System**: Real-time question answering with relevant document retrieval
- **Modular Design**: Clean, well-documented code structure for easy understanding and extension

## 📋 Prerequisites

- Python 3.7+
- Jupyter Notebook
- Ollama (for local LLM inference)
- Required Python packages:
  - `collections` (built-in)
  - `math` (built-in)
  - `requests`
  - `json` (built-in)

## 🛠️ Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/asmi-saxena/rag-implementation-from-scratch.git
   cd rag-implementation-from-scratch
   ```

2. **Install dependencies**:
   ```bash
   pip install requests
   ```

3. **Install Ollama** (for local LLM):
   - Visit [Ollama.ai](https://ollama.ai) and follow installation instructions
   - Pull the Llama2 model:
     ```bash
     ollama pull llama2
     ```

## 🎯 Usage

### Running the Notebook

1. Open the Jupyter notebook:
   ```bash
   jupyter notebook "RAG _implementation_from_scratch.ipynb"
   ```

2. Run all cells to see the complete RAG implementation in action.

### Key Components

#### 1. Document Corpus
```python
corpus_of_documents = [
    "Take a leisurely walk in the park and enjoy the fresh air.",
    "Visit a local museum and discover something new.",
    "Attend a live music concert and feel the rhythm.",
    # ... more activities
]
```

#### 2. Cosine Similarity Function
```python
def cosine_similarity(query, document):
    # Tokenize and convert to lowercase
    query_tokens = query.lower().split(" ")
    document_tokens = document.lower().split(" ")
    
    # Calculate similarity using TF-IDF approach
    # Returns similarity score between 0 and 1
```

#### 3. Document Retrieval
```python
def return_response(query, corpus):
    # Find the most similar document in the corpus
    # Returns the best matching document
```

#### 4. LLM Integration
```python
# Connect to local Ollama instance
url = 'http://localhost:11434/api/generate'
data = {
    "model": "llama2",
    "prompt": prompt.format(user_input=user_input, relevant_document=relevant_document)
}
```

## 🔍 How It Works

1. **Query Processing**: User input is tokenized and converted to lowercase
2. **Document Retrieval**: Cosine similarity is calculated between query and all documents
3. **Best Match Selection**: Document with highest similarity score is selected
4. **Context Generation**: Selected document is used as context for LLM
5. **Response Generation**: LLM generates final response using retrieved context

## 📊 Example Usage

```python
# Example query
user_input = "i like fresh air"

# Get relevant document
relevant_document = return_response(user_input, corpus_of_documents)
# Returns: "Take a leisurely walk in the park and enjoy the fresh air."

# Generate LLM response
# LLM generates personalized recommendation based on the retrieved document
```

## 🏗️ Architecture

```
User Query → Tokenization → Cosine Similarity → Document Retrieval → LLM Context → Final Response
```

## 🔧 Customization

### Adding New Documents
```python
# Add to corpus_of_documents list
corpus_of_documents.append("Your new document here")
```

### Modifying Similarity Function
```python
# Implement different similarity metrics
def jaccard_similarity(query, document):
    # Your custom similarity implementation
    pass
```

### Changing LLM Model
```python
# Update model name in the API call
data = {
    "model": "your-preferred-model",
    "prompt": prompt
}
```

## 📈 Performance Considerations

- **Scalability**: Current implementation is suitable for small to medium document collections
- **Optimization**: For larger datasets, consider using vector databases like FAISS or Pinecone
- **Caching**: Implement similarity score caching for repeated queries
- **Parallelization**: Use multiprocessing for large-scale document comparisons

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Built with Python and Jupyter Notebook
- LLM integration powered by Ollama
- Inspired by modern RAG architectures

## 📞 Support

If you have any questions or need help with the implementation, please open an issue on GitHub.

---

**Happy RAGging! 🎉** 