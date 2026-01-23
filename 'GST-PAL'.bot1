# GSTPAL.py
# Streamlit-based GST Compliance Assistant using RAG (Mistral + FAISS)

import os
import time
import re
import pandas as pd
import streamlit as st

from mistralai.client import MistralClient
from mistralai.models.chat_completion import ChatMessage

from langchain_core.documents import Document
from langchain_community.document_loaders import PyPDFLoader
from langchain_community.vectorstores import FAISS
from langchain.embeddings.base import Embeddings


# ==============================
# 🔐 Mistral API Configuration
# ==============================
os.environ["MISTRAL_API_KEY"] = "YOUR_API_KEY_HERE"
client = MistralClient(api_key=os.environ["MISTRAL_API_KEY"])


# ==============================
# 🔧 Mistral Embedding Wrapper
# ==============================
class MistralEmbeddings(Embeddings):
    def __init__(self, model_name="mistral-embed", batch_size=100, sleep_time=0.5):
        self.model_name = model_name
        self.batch_size = batch_size
        self.sleep_time = sleep_time

    def embed_documents(self, texts):
        embeddings = []
        for i in range(0, len(texts), self.batch_size):
            batch = texts[i:i + self.batch_size]
            response = client.embeddings(model=self.model_name, input=batch)
            embeddings.extend([item.embedding for item in response.data])
            time.sleep(self.sleep_time)
        return embeddings

    def embed_query(self, text):
        return self.embed_documents([text])[0]


embeddings = MistralEmbeddings()


# ==============================
# 🧹 Text Cleaning
# ==============================
def clean_markdown(text: str) -> str:
    text = re.sub(r"\*\*(.*?)\*\*", r"\1", text)
    text = re.sub(r"\*(.*?)\*", r"\1", text)
    text = re.sub(r"#+\s?", "", text)
    text = re.sub(r"[-•]\s?", "", text)
    text = re.sub(r"<[^>]+>", "", text)
    return text.strip()


# ==============================
# ✂️ Smart PDF Chunker
# ==============================
def smart_chunker(pages, section_keywords, source_name, max_chunk_size=800):
    chunks = []
    buffer = ""
    meta = {}

    for page in pages:
        for line in page.page_content.split("\n"):
            if any(kw.lower() in line.lower() for kw in section_keywords):
                if buffer:
                    chunks.append(Document(page_content=buffer.strip(), metadata=meta))
                    buffer = ""
                meta = page.metadata.copy()
                meta["section_title"] = line.strip()
                meta["source"] = source_name

            buffer += line + "\n"

            if len(buffer) > max_chunk_size:
                chunks.append(Document(page_content=buffer.strip(), metadata=meta))
                buffer = ""

        if buffer:
            chunks.append(Document(page_content=buffer.strip(), metadata=meta))
            buffer = ""

    return chunks


# ==============================
# ❓ FAQ Chunker (CSV)
# ==============================
def faq_chunker(csv_path, source_name):
    try:
        df = pd.read_csv(csv_path, header=None, encoding="utf-8")
    except UnicodeDecodeError:
        df = pd.read_csv(csv_path, header=None, encoding="ISO-8859-1")

    chunks = []
    for _, row in df.iterrows():
        question = str(row[1]).strip()
        answer = str(row[4]).strip()

        if question and answer:
            content = f"Q: {question}\nA: {answer}"
            chunks.append(
                Document(page_content=content, metadata={"source": source_name})
            )

    return chunks


# ==============================
# 📂 Section Keywords
# ==============================
SECTION_KEYWORDS = [
    "Section", "Penalty", "Prosecution", "Confiscation", "Offences",
    "Imprisonment", "Waiver", "Detention", "Seizure",
    "Rate", "HSN", "Tariff"
]


# ==============================
# 📄 Load Documents
# ==============================
@st.cache_data(show_spinner="Loading GST documents...")
def load_documents():
    documents = []

    pdf_sources = [
        ("Beginners-guide-to-GST.pdf", "Beginners_GST"),
        ("penalty_guidelines.pdf", "Penalty_Guidelines"),
        ("GST-New-Rates-Sep.pdf", "GST_Rates"),
        ("New GST_FAQs.pdf", "GST_FAQs"),
        ("New_GST_Reforms.pdf", "GST_Reforms"),
    ]

    for path, name in pdf_sources:
        loader = PyPDFLoader(path)
        pages = loader.load()
        documents.extend(
            smart_chunker(pages, SECTION_KEYWORDS, source_name=name)
        )

    documents.extend(faq_chunker("gst_faq_details.csv", "GST_FAQ_CSV"))
    return documents


# ==============================
# 🔗 Build Vector Store
# ==============================
@st.cache_data(show_spinner="Building vector database...")
def build_vectorstore():
    docs = load_documents()
    texts = [doc.page_content for doc in docs]
    metadatas = [doc.metadata for doc in docs]

    vectors = embeddings.embed_documents(texts)
    text_vector_pairs = list(zip(texts, vectors))

    vectorstore = FAISS.from_embeddings(text_vector_pairs, embeddings)

    for i, doc in enumerate(vectorstore.docstore._dict.values()):
        doc.metadata = metadatas[i]

    return vectorstore


vectorstore = build_vectorstore()


# ==============================
# 🤖 RAG Chatbot
# ==============================
def run_chatbot(query: str) -> str:
    query_vector = embeddings.embed_query(query)
    results = vectorstore.similarity_search_by_vector(query_vector, k=5)

    if not results:
        return "The document does not contain specific guidance on this."

    context = "\n\n".join(
        clean_markdown(doc.page_content) for doc in results
    )

    prompt = f"""
You are a GST compliance assistant trained on official GST documents.

Answer strictly using the context below.
Limit your answer to 150 words.

Context:
{context}

Question:
{query}

Answer:
"""

    response = client.chat(
        model="mistral-medium",
        messages=[ChatMessage(role="user", content=prompt)]
    )

    return response.choices[0].message.content.strip()


# ==============================
# 🌐 Streamlit UI
# ==============================
st.set_page_config(page_title="GSTPAL", layout="centered")
st.title("GSTPAL")
st.markdown("AI-powered GST guidance using official documents")

if "chat_history" not in st.session_state:
    st.session_state.chat_history = []

query = st.text_input("Ask your GST question:")

if query:
    answer = run_chatbot(query)
    st.session_state.chat_history.append((query, answer))

for q, a in reversed(st.session_state.chat_history):
    st.markdown(f"**You:** {q}")
    st.markdown(f"**GSTPAL:** {a}")
    st.markdown("---")
