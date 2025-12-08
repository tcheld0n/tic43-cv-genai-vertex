## 🏗️ Arquitetura do Pipeline RAG

A solução foi implementada seguindo um **pipeline de 5 estágios** para garantir a precisão na recuperação da informação:

### 📊 Diagrama do Fluxo

```
┌─────────────────┐
│   Documento     │
│   PDF (CF)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  1. Ingestão    │  PyPDFLoader
│     de Dados    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  2. Chunking    │  RecursiveCharacterTextSplitter
│                 │  (chunk_size=1000, overlap=200)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3. Embedding   │  OpenAIEmbeddings
│                 │  (text-embedding-3-small)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  4. Vector      │  ChromaDB
│     Store       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  5. Retrieval   │  RetrievalQA
│  & Generation   │  + Custom Prompt
└────────┬────────┘
         │
         ▼
    Resposta Final
```

### 📋 Detalhamento dos Estágios

#### 1. **Ingestão de Dados**
- **Ferramenta**: `PyPDFLoader`
- **Função**: Carregamento do PDF da Constituição Federal Brasileira
- **Saída**: Documentos estruturados em páginas

#### 2. **Chunking (Fragmentação)**
- **Ferramenta**: `RecursiveCharacterTextSplitter`
- **Parâmetros**: 
  - `chunk_size=1000`: Tamanho máximo de cada fragmento
  - `chunk_overlap=200`: Sobreposição entre fragmentos para manter contexto semântico
- **Objetivo**: Dividir o documento em pedaços menores e gerenciáveis, preservando o contexto

#### 3. **Embedding (Vetorização)**
- **Modelo**: `text-embedding-3-small` (OpenAI via OpenRouter)
- **Função**: Converter cada chunk de texto em um vetor numérico de alta dimensão
- **Resultado**: Representação vetorial que captura o significado semântico do texto

#### 4. **Vector Store (Armazenamento Vetorial)**
- **Banco de Dados**: ChromaDB
- **Função**: Armazenar os embeddings para recuperação eficiente
- **Vantagem**: Busca por similaridade vetorial (semantic search) muito mais rápida que busca textual

#### 5. **Retrieval & Generation (Recuperação e Geração)**
- **Cadeia**: `RetrievalQA` (LangChain)
- **Processo**:
  1. **Retrieval**: Busca os chunks mais relevantes no vector store baseado na pergunta do usuário
  2. **Generation**: Usa o LLM para gerar uma resposta baseada nos chunks recuperados
- **Customização**: System Prompt personalizado que:
  - Define a persona do assistente (especialista em Constituição)
  - Previne alucinações (força uso apenas do contexto fornecido)
  - Restringe respostas ao contexto jurídico do documento