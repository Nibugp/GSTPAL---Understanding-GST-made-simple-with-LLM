# GSTPAL — Understanding GST Made Simple with LLM

## Business Understanding
- India’s GST framework simplifies the country’s tax structure by merging multiple levies into a single unified system.
- This consolidation improves transparency and consistency.
- Recent GST reforms:
  - Lowered rates on necessities
  - Introduced pre-filled returns
  - Simplified tax slabs for easier compliance
- Business owners often struggle to find accurate GST information quickly.
- This project provides real-time, trustworthy GST data.

## Data Understanding
- Data sources included:
  - Departmental PDFs
  - Frequently Asked Questions (FAQs)
  - Current GST rate schedules
- Documents were loaded and processed.
- Information was divided into semantically meaningful units.
- A structured and complete knowledge base was created.

## Data Preparation
- Raw documents and FAQs were cleaned and processed.
- Markdown formatting was removed.
- Data was chunked into smaller semantic units.
- Metadata was added to track content origin.
- Processed data was then fed into the model.

## Modeling
- A Retrieval-Augmented Generation (RAG) model was built.
- Embeddings were generated using **Mistral AI**.
- **FAISS vector store** retrieves the most relevant information efficiently.
- The system returns accurate GST answers based on query context.

## Evaluation
- Generated responses are compared with ground truth.
- Cosine similarity is used for evaluation.
- Responses are classified using a **0.75 similarity threshold**.
- Accuracy and average similarity scores ensure reliability.
- The system produces audit-friendly and regulatory-ready results.
