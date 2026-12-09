How does RAG actually work behind the scenes, from raw documents to AI-generated answers? RAG(Retrieval-Augmented Generation) is one of the most important building blocks of enterprise AI. But building a reliable RAG system involves much more than connecting a vector database to an LLM.

There are **3 key stages** to understand

**1**. **Data Preparation (Before a query arrives)**
 This is where the knowledge base is built

 - Collect documents, PDFs and web content
 - Split documents into smaller chunks
 - Convert text into vectors using an embedding model
 - Store the vectors in a vector database
 - Make the indexed knowledge ready for search

**2**. **Retrieval (When a user asks a question)**
Now the system find the most relevant information

 - Convert the user query into an embedding
 - Search the vector database for similar content
 - Retrieve the top matching chunks
 - Pass the relevant to context to the LLM.

**3**. **Generation (Creating the final answer)**
This is where the LLM uses the retrieved context.

 - Combine the system prompt, user query and retrieved context
 - Check whether enough context is available
 - Generate the final response with citations
 - If context is insufficient apply additional steps such as memory, reranking or filters


<img width="800" height="1000" alt="1796628020182" src="https://github.com/user-attachments/assets/54a7cf7f-1f5e-435a-93c9-2fb181cae4b9" />

### What is Chunking?

- We split documents into smaller, meaningful pieces.

  #### Why chunk is important?

    - Easier to serach
    - Better Accuracy
    - Works within token limits
    - Retrieve the info faster
 
 ### What is Embedding?

  - Dense numerical representation or vector representation of a word or a sentence or document or a book.
  - So, we convert text into numbers (vectors) that represent meaning and understand context.

### What is Vector DB?

- A specialized Database that stores vector embeddings.
- It finds the most relevant information based on meaning, not exact keywords. This is critical for natural language search, documents, FAQs and knowledge bases
