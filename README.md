# GSTPAL---Understanding-GST-made-simple-with-LLM

1. **Business Understanding**
India’s GST framework simplifies the country’s tax structure by merging multiple levies into a single and unified system. This consolidation brings greater transparency and consistency. The GST reforms that have been implemented recently have lowered the rates on necessities, added the pre-filled returns and made the tax slabs simpler to understand and easy to comply. To seek accurate information by business owners it usually takes them ages to find the necessary information. This initiative enables the users to have real-time trustworthy GST data.

2. **Data Understanding** 
Documented records such as departmental PDFs, frequently asked questions, and most of the current rate schedules were loaded, and processed. The information was extracted and subdivided into semantically significant units making the system have a structured and complete knowledge base.

3. **Data Preparation**
Raw documents and FAQs were broken and processed carefully after. Markdown formatting was stripped out, and it was broken into small semantically meaningful bits with metadata added to them to trace their origin, and then consumed by the model.

4.**Modeling**
A RAG model was created in order to drive the assistant. This model involves the use of Mistral AI to generate embeddings and FAISS vector store to access the most relevant information in the knowledge base with a query in the most efficient manner.

5.**Evaluation** 
Evaluation module compares generated responses with ground truth through cosine similarity, classifies them through a threshold (0.75) and calculates accuracy and average similarity to produce reliable and audit friendly results to a wide range of regulatory queries.



