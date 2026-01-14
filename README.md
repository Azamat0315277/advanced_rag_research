# Advanced RAG Research

A comprehensive research repository exploring advanced Retrieval-Augmented Generation (RAG) techniques using LlamaIndex. This project demonstrates various sophisticated RAG approaches that improve upon basic semantic search by implementing context-aware retrieval strategies.

## Overview

This repository contains implementations and comparisons of different RAG techniques, progressing from basic vector retrieval to advanced methods that enhance context understanding and retrieval accuracy. All implementations use a sample document about a recommendation system to demonstrate the effectiveness of each approach.

## RAG Techniques Implemented

### 1. Basic RAG
A foundational implementation using simple vector similarity search:
- Document loading with `SimpleDirectoryReader`
- Vector indexing with OpenAI embeddings
- Direct query-response pipeline
- Baseline for comparison with advanced techniques

### 2. Sentence Window Retrieval
An advanced technique that maintains context around retrieved sentences:
- **Window Size**: Configurable context window (default: 3 sentences)
- **Metadata Preservation**: Stores both original text and surrounding context
- **Post-Processing**: Metadata replacement to expand retrieved chunks
- **Reranking**: Uses `SentenceTransformerRerank` with BAAI/bge-reranker-base
- **Benefits**: Provides more coherent context while maintaining precise retrieval

### 3. Auto-Merging Retrieval
A hierarchical approach that intelligently merges related chunks:
- **Hierarchical Parsing**: Multi-level chunking (2048, 512, 128 tokens)
- **Smart Merging**: Automatically combines related leaf nodes
- **Context Aggregation**: Retrieves fine-grained chunks and merges parent contexts
- **Adaptive Retrieval**: Balances precision and context breadth
- **Benefits**: Reduces context fragmentation and improves answer quality

### 4. MongoDB Vector Store Integration
Production-ready implementation using MongoDB Atlas for vector storage:
- **Persistent Storage**: Vectors stored in MongoDB Atlas
- **Scalable Architecture**: Handles large document collections
- **Vector Search Index**: Native MongoDB Atlas vector search
- **Distributed Deployment**: Compatible with local and cloud Atlas instances
- **Benefits**: Production scalability, persistence, and distributed search capabilities

## Technology Stack

### Core Framework
- **LlamaIndex**: Orchestration framework for RAG pipelines
- **Python 3.11+**: Programming language

### Models
- **LLM**: OpenAI GPT-4o-mini / GPT-4.1-mini
- **Embeddings**: BAAI/bge-small-en-v1.5 (HuggingFace)
- **Reranker**: BAAI/bge-reranker-base

### Vector Storage
- **Local**: In-memory vector storage
- **Database**: MongoDB Atlas Vector Search

### Additional Libraries
- `pymongo`: MongoDB integration
- `python-dotenv`: Environment configuration
- `pandas`, `matplotlib`, `seaborn`, `scikit-learn`: Data analysis and visualization

## Installation

### Prerequisites
- Python 3.11 or higher
- OpenAI API key
- MongoDB Atlas account (for MongoDB examples)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd advanced_rag_research
```

2. Install dependencies using uv (recommended):
```bash
uv sync
```

Or using pip:
```bash
pip install -e .
```

3. Configure environment variables:
```bash
# Create .env file
echo "OPENAI_API_KEY=your_api_key_here" > .env
```

4. (Optional) Set up MongoDB Atlas:
```bash
# For local development
atlas deployments start

# Or connect to cloud instance with your connection string
```

## Usage

### Running the Notebook

Open and run the Jupyter notebook:
```bash
jupyter notebook advanced-rag.ipynb
```

### Example Queries

The notebook includes example queries demonstrating each technique:

```python
# Basic RAG
response = query_engine.query("What main components of system")

# Sentence Window
response = query_engine.query(
    "What is the primary purpose of the QuantitiesRecommendationService?"
)

# Auto-Merging
response = automerging_query_engine.query(
    "How does the QualityOfRecommendations setting impact the behavior?"
)

# MongoDB Integration
response = query_engine.query(
    "How does the output directly influence the final schedule?"
)
```

## Project Structure

```
advanced_rag_research/
├── advanced-rag.ipynb          # Main notebook with all implementations
├── pyproject.toml              # Project dependencies and configuration
├── .gitignore                  # Git ignore rules
├── .env                        # Environment variables (not tracked)
├── README.md                   # This file
├── sentence_index/             # Local sentence window index cache
└── merging_index/              # Local auto-merging index cache
```

## Key Features

### Retrieval Enhancement
- **Context Preservation**: Maintains semantic context around retrieved chunks
- **Hierarchical Processing**: Multi-level document parsing and retrieval
- **Reranking**: Secondary relevance scoring for improved precision

### Performance Optimization
- **Index Persistence**: Caches built indices for faster subsequent queries
- **Batch Processing**: Efficient document ingestion and indexing
- **Configurable Parameters**: Tunable similarity thresholds and context windows

### Production Readiness
- **Vector Database Integration**: MongoDB Atlas for scalable storage
- **Modular Architecture**: Reusable functions for index building and querying
- **Error Handling**: Robust index creation and loading logic

## Research Insights

This repository demonstrates that:

1. **Basic RAG** provides decent results but may lose context
2. **Sentence Window** significantly improves context coherence
3. **Auto-Merging** handles hierarchical information better
4. **MongoDB Integration** enables production-scale deployments

Each technique shows measurable improvements in answer quality and context relevance for complex queries.

## Future Enhancements

Potential areas for expansion:
- Comparison benchmarks with evaluation metrics
- Additional RAG techniques (Hybrid search, Graph RAG, etc.)
- Multi-modal document support
- Query optimization and caching strategies
- A/B testing framework for technique comparison

## Contributing

Contributions are welcome! Areas of interest:
- New RAG techniques and implementations
- Performance benchmarks and evaluations
- Documentation improvements
- Bug fixes and optimizations

## License

[Specify your license here]

## References

- [LlamaIndex Documentation](https://docs.llamaindex.ai/)
- [MongoDB Atlas Vector Search](https://www.mongodb.com/docs/atlas/atlas-vector-search/)
- [BGE Embedding Models](https://huggingface.co/BAAI/bge-small-en-v1.5)
- [Sentence Transformers](https://www.sbert.net/)

## Contact

[Add your contact information or contribution guidelines]
