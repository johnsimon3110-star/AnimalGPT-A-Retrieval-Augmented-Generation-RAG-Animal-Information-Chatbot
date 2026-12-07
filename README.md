# AnimalGPT: A Retrieval-Augmented Generation (RAG) Animal Information Chatbot

## 1. Project Overview

AnimalGPT is a Retrieval-Augmented Generation (RAG) chatbot designed to answer questions about animals using a curated animal knowledge base.

The system retrieves relevant information from stored animal documents and uses a language model to generate clear, context-based answers. It provides an interactive chatbot interface through Streamlit.

## 2. Project Objectives

- Develop a simple RAG-based question-answering application.
- Build a knowledge base containing information about different animal species.
- Generate text embeddings using Sentence Transformers.
- Retrieve relevant animal information using FAISS.
- Generate answers using the FLAN-T5 language model.
- Provide an interactive chatbot interface using Streamlit.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Embedding model |
| FAISS | Vector similarity search |
| FLAN-T5-base | Answer generation |
| Hugging Face Transformers | Language model loading |
| Streamlit | Web application interface |

## 4. System Architecture

The application follows this workflow:

1. User enters an animal-related question.
2. Sentence Transformers converts the question into an embedding.
3. FAISS searches the vector database for relevant animal documents.
4. The top two relevant documents are retrieved.
5. The retrieved information and question are passed to FLAN-T5.
6. FLAN-T5 generates an answer based on the retrieved context.
7. The answer is displayed in the Streamlit interface.

## 5. Knowledge Base

The knowledge base contains 31 animal records covering different groups:

- Mammals
- Birds
- Reptiles
- Marine animals
- Amphibians
- Insects
- Fish

Each animal record includes information such as:

- Animal name
- Scientific name
- Classification
- Habitat
- Diet
- Behaviour
- Physical characteristics
- Reproduction
- Lifespan
- Conservation status

## 6. Installation

Install the required Python libraries:

```bash
pip install sentence-transformers faiss-cpu transformers torch streamlit
```

## 7. Running the Project

The project was developed and tested using Google Colab.

1. Open the provided `AnimalGPT_RAG_Chatbot.ipynb` notebook in Google Colab.
2. Run the notebook cells in order.
3. Install the required dependencies.
4. Load the animal knowledge base.
5. Generate embeddings and build the FAISS index.
6. Load the FLAN-T5 model.
7. Launch the Streamlit application.
8. Open the generated application link to interact with the chatbot.

## 8. Example Questions

Users can ask questions such as:

- What do tigers eat?
- Where do penguins live?
- What is the scientific name of a blue whale?
- How do honey bees behave?
- Compare a lion and a tiger.
- What is the scientific name of a kangaroo?

If the requested information is not available in the knowledge base, the system is instructed to respond:

"I do not have this information in my animal knowledge base."

## 9. Project Structure

```text
AnimalGPT/
│
├── AnimalGPT_RAG_Chatbot.ipynb
├── README.md
└── requirements.txt
```

The notebook contains the knowledge base, embedding generation, FAISS indexing, retrieval, language model integration, testing, and Streamlit application code.

## 10. Limitations

- The chatbot depends on its predefined knowledge base.
- It does not retrieve information from the live internet.
- Answer quality depends on the relevance of retrieved documents and the language model.
- The knowledge base currently contains 31 animal records.
- The application is a demonstration prototype rather than a production-ready system.

## 11. Future Improvements

- Expand the animal knowledge base.
- Add more animal species and detailed information.
- Improve retrieval accuracy using more advanced embedding models.
- Add conversation history.
- Evaluate retrieval and answer-generation performance.
- Deploy the chatbot online for wider access.

## 12. Author

**Simon John**  
Department of Artificial Intelligence  
Atlas University Istanbul

## 13. References

- Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems, 33*, 9459–9474. https://arxiv.org/abs/2005.11401
- Reimers, N., & Gurevych, I. (2019). Sentence-BERT: Sentence embeddings using Siamese BERT-networks. *Proceedings of EMNLP-IJCNLP 2019*. https://doi.org/10.18653/v1/D19-1410
- Hugging Face. (n.d.). *FLAN-T5-base*. https://huggingface.co/google/flan-t5-base
- Facebook AI Research. (n.d.). *FAISS*. https://github.com/facebookresearch/faiss
- Streamlit. (n.d.). *Streamlit documentation*. https://docs.streamlit.io/

---

**Note:** This project was developed for educational and demonstration purposes to illustrate how Retrieval-Augmented Generation combines information retrieval with language generation.
