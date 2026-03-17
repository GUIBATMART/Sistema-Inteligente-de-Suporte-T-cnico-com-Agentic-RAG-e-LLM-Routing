# 🤖 Sistema de Suporte Técnico com Agentic RAG e LLM Routing

Este projeto implementa um sistema inteligente de suporte técnico via aplicação web, utilizando uma arquitetura moderna de **Agentic RAG (Retrieval-Augmented Generation)** com **roteamento dinâmico de LLMs**.

A aplicação analisa a intenção do usuário e decide automaticamente entre buscar informações em uma base de conhecimento interna (RAG) ou realizar pesquisas na web, garantindo respostas mais precisas e contextualizadas.

---

## 🚀 Funcionalidades

- 🔍 Recuperação de contexto com RAG (FAISS)
- 🌐 Fallback para busca na web
- 🧠 Roteamento inteligente com LangGraph
- 🤖 Integração com LLMs via Groq
- ⚡ Uso de modelos otimizados (LLM e SLM)
- 🧩 Few-Shot Prompting para melhorar respostas
- 💬 Interface web interativa com Streamlit

---

## 🧠 Arquitetura

O sistema segue o conceito de **Agentic AI**, onde um agente decide como responder:

Usuário → Classificador de Intenção → Roteador (LangGraph)  
→ (RAG - FAISS) OU (Web Search)  
→ LLM (Groq)  
→ Resposta final  

---

## ⚙️ Tecnologias Utilizadas

- Python  
- Streamlit  
- LangChain  
- LangGraph  
- FAISS (Vector Store)  
- Groq API (LLMs)  
- HuggingFace Embeddings  
- Sentence Transformers  
