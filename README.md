# Evidence-Grounded PDF Retrieval Assistant (Offline)

## Objective
Search a PDF, retrieve relevant passages and return source excerpts with page numbers. The included version runs fully offline and needs no API key.

## Important scope clarification
The original archive included a LangGraph/Groq agent script and architecture README, but the script contains a broken query loop and requires external services/API credentials; the complete backend/frontend code described in the README was not present in the uploaded ZIP. This package rebuilds the core retrieval workflow as a reliable offline baseline. It does not claim to be the original deployed microservice application or a fully generative RAG system.

## Run
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m src.ask --question "When did the Dow Jones Industrial Average peak in 1929?"
python -m pytest -q
```

## How it works
1. Extract text from every PDF page using `pypdf`.
2. Split text into overlapping word chunks while retaining page numbers.
3. Convert chunks and the question into TF-IDF vectors.
4. Rank passages with cosine similarity.
5. Return the most relevant source sentences with page citations; refuse when evidence is too weak.

## Outputs
Run `python -m src.ask --question "..."` to get JSON evidence results. The sample query has been used in the included smoke test.

## Study order
1. PDF parsing and page-level source tracking.
2. Chunk size and overlap trade-offs.
3. Bag-of-words and TF-IDF.
4. Cosine similarity and top-k retrieval.
5. Retrieval confidence thresholding.
6. Why the offline system returns quotations rather than inventing a fluent answer.
7. How a future LLM generator could be added with citation checks and a bounded retry policy.
