
### Type 1: Naive RAG:
   Search -> pick top results -> answer
   
 -> The most basic version
 -> Just retrieves chunks and sends them to the model

 Problem:
  -> Might pick irrelevant or incomplete info

### Type 2: HyDE RAG (Hypothetical Document Embedding)
   Generate a fake answer -> use it to search better

 -> AI first imagines a possible answer
 -> Then uses that to find better documents

 Benefit:
  -> Better retrieval for vague question
    
### Type 3: Corrective RAG
   Check if retrieved data is good -> fix if not
     
  -> Adds verification step
  -> If retrieval is bad -> it retries or corrects

  Think:
   Self-corrective RAG

### Type 4: Graph RAG
 Uses relationships between data(like a knowledge graph)

 -> Instead of chunks -> uses connected data
 -> Understands relationshops

 Great for:
 Complex queries with relationships

 ### Type 5: Hybrid RAG
  Combine multiple search methods

  -> keyword search (BM25)
  -> Semantic search (embedding)

  Result: 
   More accurate retrieval

 ### Type 6: Adaptive RAG
    Chooses the best strategy depending on the question

 -> Not all queries are same
 -> System adapts dynamically

    Think:
     Smart decision making RAG

 ### Type 7: Multimodal RAG
     Works with text + images + PDFs + more

 -> Not limited to text
 -> Can retrieve from multiple formats

  Useful for:
   Documents, diagrams, videos

   ### Type 8: Agentic RAG
    RAG + AI agents that plan and act

    -> AI doesn't just retrieve
    -> It decides steps, tools and actions

    Think:
      RAG + reasoning + actions
      
