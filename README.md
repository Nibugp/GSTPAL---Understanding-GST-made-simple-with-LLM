# GSTPAL — Understanding GST Made Simple with LLM

## Business Understanding
- India’s GST framework simplifies the country’s tax structure by merging multiple levies into a single unified system.
- This consolidation brings greater transparency and consistency.
- Recent GST reforms have:
  - Lowered rates on necessities
  - Introduced pre-filled returns
  - Simplified tax slabs for easier compliance
- Business owners struggle to find accurate GST information quickly.
- This initiative enables users to access real-time, trustworthy GST data.

## Data Understanding
- Data sources included:
  - Departmental PDFs
  - Frequently Asked Questions (FAQs)
  - Current GST rate schedules
- Documents were loaded and processed systematically.
- Information was extracted and subdivided into semantically meaningful units.
- A structured and complete knowledge base was created.

## Data Preparation
- Raw documents and FAQs were:
  - Cleaned
  - Chunked into small semantic units
- Markdown formatting was stripped.
- Metadata was added to each chunk to ensure traceability.
- Processed data was consumed by the model.

## Modeling
- A RAG (Retrieval-Augmented Generation) model was created.
- Components used:
  - Mistral AI → embedding generation
  - FAISS → vector store for similarity search
- The model retrieves the most relevant GST information for each query efficiently.

## Evaluation
- Generated responses are compared with ground truth.
- Evaluation uses:
  - Cosine similarity
  - Threshold classification (0.75)
- Metrics calculated:
  - Accuracy
  - Average similarity score
- Ensures audit-friendly and regulatory-grade reliability.
