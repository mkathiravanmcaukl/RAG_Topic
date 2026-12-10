
### 1) Fixed-size Chunking:
  -> Cut every N characters. Simple as scissors.
  -> Split text into chunks of equal size - like cutting a pizza into 8 same-size slices, even if some toppings get split in half.

  PROS:
    Fast, dead simple
  CONS:
    Breaks sentences mid-word

### 2) Recursive Chunking:
  -> Try big splits first. Then smaller. Then smaller
  -> Try splitting by paragraph first. Too big? Try sentences. Still too big? Try words. It keeps zooming in until pieces fit

  PROS:
   Respects natural boundaries
  Cons:
    A bit slower than fixed.

### 3) Document-based chunking:
   -> Follow the document's own structure
   -> Use the document's build-in structure- heading in a Word doc, functions in code, slides in a deck. Each section becomes one chunk.
   -> It will split the chunk based on the document structure weather it is paragraph or sentence

   PROS:
     Keeps meaning together
   CONS:
      Needs structured input

### 4) Semantic Chunking:
   -> Group sentences that mean similar things.
   -> Read sentences and group ones that talk about the same topic. When the topic shifts, start a new chunk - like chapter breaks in a story.

   PROS:
     Topic-coherent chunks
   CONS:
      Needs embeddings + compute

 ### 5) Query-aware chunking:
    -> Chunk differently based on the question being asked.
    -> If someone asks about pricing. pull tight chunks around money sections. If they ask about history, pull broader chunks. The query shapes the cut.

  PROS:
     Highly releavant answers
  CONS:
     Must re-chunk per query

### 6) Metadata-aware chunking:
   -> Attach labels- author, date, section - to every chunk.
   -> Every chunk carries a sticky note: who wrote it, when , which page, what section. Now the AI can filter("Only show me 2024 chunks")

  PROS:
    Filter+search precisely
    
  CONS:
    Extra setup work

### 7) LLM-based chunking:
  -> Let an AI decide where to cut.
  -> Hand the document to an LLM and ask: "Split this into meaningful chunks". It reads, understands, and decides - like an editor reviewing a draft

  PROS:
    Human-like judgement
    
  CONS:
    Expensive + slow

 ### 8) Agentic Chunking:
  -> An AI agent decides the strategy, then chunks
  -> An Agent looks at the document, picks the best chunking method, tries it, checks the result, and adjust -like a chef tasting and re-seasoning.

  PROS:
   Adaptive + smartest results

  CONS:
   Most complexity + costly


So based on the above strategies the summary as below

Fixed Size -> Equal slices, ignore meaning

Recursive -> zoom in until it fits

Document based -> follow the structure

Semantic -> group by meaning

Query-aware -> shaped by the question

Metadata-aware -> add sticky labels

LLM-based - AI decides where to cut

Agentic - AI picks the strategy + adapts
