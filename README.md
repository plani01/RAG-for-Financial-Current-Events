# Overview
This is a Proof-of-Concept for a Current-Event Financial RAG System.  
  
**Motivation:** The RAG system seeks to improve the quality of fiancial responses for the open-source model: Llama 3.1-8B-Instruct. The main goal is to provide a cheap, local runtime system that can provide up-to-date financial news and info. 

**Text Sources:** Recent FOMC meeting minutes, company 10-k filings, and quarterly earnings call transcripts.  

**Architecture Summary:** 
- Chat Model: Llama3.1-8B-Instruct
- Embedding Model (Financial Lanugage Fine-Tuned): Marsilia-Embeddings-EN-Large
- Embedding Store: JSON file 
- Similarity Search: FAISS  

**Tech Stack:** Hugging Face's Transformers and API, pyTorch, FAISS 

!['Image From Presentation'](/images/img1.png)

**Experiments Performed:**
- different embedding models. 
- different chunking strategies (sentence, fixed word, fixed word+overlap). 
- varied number of chunks to retrieve and add to chat context. 

**Outcome:**
RAG system outperformed baseline. RAG system was able to retreive human-annotated chunks (measured via precision and recall of top-k chunks). 