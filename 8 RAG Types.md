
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
    
