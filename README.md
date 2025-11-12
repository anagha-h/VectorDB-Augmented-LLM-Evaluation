# Do Vector Databases Help LLMs Plan?  
*A small, readable study with grid-world puzzles*

This project compares two ways to solve tiny path-finding puzzles (think: a little maze on a grid):

1) **LLM alone**  
2) **LLM + a small “memory”** (a vector database) that supplies a few similar, solved examples before the model answers.

**Model:** Llama-3.2-11B-Vision-Instruct  
**Vector DB:** FAISS  
**Task:** Get from a start cell to a goal cell without stepping on obstacles.

---

## Why this exists

LLMs can reason in language, but planning step-by-step is still hit-or-miss. We run a clean A/B test to see if giving the model a short memory of similar past puzzles (retrieval-augmented generation, or **RAG**) actually helps.

---

## What you’ll find here

- **Two modes to compare**
  - **Stand-alone:** the model solves the puzzle with only the new grid.
  - **With memory (RAG):** the model also sees a few similar, solved grids pulled from FAISS.
- **Simple puzzles:** tiny grid-worlds with a start, a goal, and walls.
- **A small scoreboard:** success rate (did it reach the goal?), path quality (how short is the route?), and rough speed.

---

## How it works (plain English)

1. We create a bunch of toy grids and their shortest paths (ground truth).  
2. In the **stand-alone** run, the model is asked to return a path for each new grid.  
3. In the **RAG** run, we first search the vector database (FAISS) for a few similar, already-solved grids, show those to the model, and then ask it to solve the new one.  
4. We compare the outcomes.

---

## What to look at

- **Does memory help on tougher grids?**  
- **Are the paths shorter or simply more likely to be valid?**  
- **How many examples to retrieve (k) is “enough”?**

---

## Quick start (light)

- Install Python and the usual ML packages.  
- Get access to the model on Hugging Face: `meta-llama/Llama-3.2-11B-Vision`.  
- Run the two comparisons (stand-alone vs. RAG) using the provided scripts or notebook.  
- Open the results to see the small scoreboard and a few example grids.

> On smaller machines, swap in a lighter model for quick sanity checks—the comparison idea stays the same.

---

## Requirements (minimal)

- Python 3.10+  
- Access to `meta-llama/Llama-3.2-11B-Vision` on Hugging Face  
- FAISS (CPU or GPU)  
- Standard Python stack (Transformers / Torch)

---

## Limitations (so you don’t over-claim)

- Grid-world is a toy setting; real-world planning is messier.  
- Retrieval quality matters. Bad matches = noisy “help.”  
- Bigger models aren’t always better if the memory you fetch is off-topic.

---

## References

- Llama 3.2 model card: https://huggingface.co/meta-llama/Llama-3.2-11B-Vision  
- RAG background talks:  
  - https://www.youtube.com/watch?v=zGqQGtmXFQ8&t=765s  
  - https://www.youtube.com/watch?v=9Thc6hRw2Gs&t=2s

---

## Credits & license

Built with Llama-3.2-11B-Vision-Instruct and FAISS.  