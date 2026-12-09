How does RAG actually work behind the scenes, from raw documents to AI-generated answers? RAG(Retrieval-Augmented Generation) is one of the most important building blocks of enterprise AI. But building a reliable RAG system involves much more than connecting a vector database to an LLM.

There are **3 key stages** to understand

**1**. Data Preparation (Before a query arrives)
 This is where the knowledge base is built

 - Collect documents, PDFs and web content
 - Split documents into smaller chunks
 - Convert text into vectors using an embedding model
 - Store the vectors in a vector database
 - Make the indexed knowledge ready for search
