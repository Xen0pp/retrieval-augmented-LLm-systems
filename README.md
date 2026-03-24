# LangChain Projects & Tutorials 🚀

A comprehensive collection of LangChain tutorials and practical examples demonstrating the Lang Chain Expression Language (LCEL) and advanced LLM applications. This repository showcases various chatbot implementations, conversational AI, RAG systems, and vector retrieval techniques using modern generative AI frameworks.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Notebooks Guide](#notebooks-guide)
- [Requirements & Installation](#requirements--installation)
- [Environment Setup](#environment-setup)
- [Getting Started](#getting-started)
- [Features](#features)
- [Project Modules](#project-modules)
- [Usage Examples](#usage-examples)
- [Dependencies](#dependencies)
- [Contributing](#contributing)
- [License](#license)
- [Resources](#resources)

## 📊 Project Overview

This repository contains practical, hands-on tutorials for learning and implementing LangChain applications. It covers:

- **LLM Integration**: Using Groq's Gemma2 model with LangChain
- **Conversational AI**: Building stateful chatbots with message history
- **LCEL Chains**: Lang Chain Expression Language patterns and best practices
- **RAG Systems**: Retrieval-Augmented Generation implementation
- **Vector Databases**: Integration with Chroma and similarity search
- **Prompt Engineering**: Advanced prompt templates and management
- **Message History Management**: Handling conversation context effectively

**Ideal for**: Data Science instructors, LLM enthusiasts, students learning generative AI, and developers building AI-powered applications.

## 📁 Repository Structure

```
GenAI_LangChain/
│
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
├── .env.example                       # Environment variables template
├── .gitignore                         # Git ignore patterns
│
├── LCEL/                              # Lang Chain Expression Language tutorials
│   ├── simplellmLCEL.ipynb           # 1. Basic LCEL concepts and patterns
│   ├── chatbots.ipynb                # 2. Building stateful chatbots with memory
│   ├── conversationqa.ipynb          # 3. Conversational Q&A systems
│   └── vectorretriever.ipynb         # 4. Vector retrieval and RAG systems
│
└── ml_planner_500.json               # ML system design prompts dataset (500 examples)
```

### Directory Descriptions

- **LCEL/**: Contains all Jupyter notebooks organized by complexity and topic:
  - Start with `simplellmLCEL.ipynb` for foundational concepts
  - Progress to advanced topics in other notebooks
  
- **ml_planner_500.json**: A comprehensive dataset of ML system design scenarios with constraints and solutions, useful for training and fine-tuning models.

## 📚 Notebooks Guide

### 1. **simplellmLCEL.ipynb** - Foundation
**Focus**: Introduction to LCEL and basic LLM interactions
- Loading environment variables and API keys
- Initializing LLMs (Groq's Gemma2-9b-It model)
- Basic LLM invoke patterns
- Introduction to message classes (HumanMessage, AIMessage)
- Simple prompting and responses

**Duration**: ~15-20 minutes  
**Prerequisites**: Python, Jupyter, API key for Groq

---

### 2. **chatbots.ipynb** - Advanced Chatbots ⭐
**Focus**: Building stateful, memory-aware conversational chatbots
- Message history management with `ChatMessageHistory`
- Persistent conversation state using `RunnableWithMessageHistory`
- Session management and multi-session support
- Prompt templates with `ChatPromptTemplate`
- Message trimming to manage context windows
- Token-aware message management
- System instructions and role-based prompting

**Key Concepts**:
- Session-based conversation management
- Dynamic context window handling
- Multi-user support with session IDs
- Conversation history persistence

**Duration**: ~45-60 minutes  
**Skills Gained**: Building production-ready chatbots

**Example Use Cases**:
- Customer support chatbots
- Personal AI assistants
- Multi-turn conversational applications

---

### 3. **conversationqa.ipynb** - Conversational QA
**Focus**: Building question-answering systems with conversational context
- Q&A chains with memory
- Handling follow-up questions
- Context-aware responses
- Document-based Q&A integration
- Conversation flow management

**Key Learning Outcomes**:
- Implementing retrieval-augmented Q&A
- Maintaining conversation context for follow-ups
- Building domain-specific Q&A systems

**Duration**: ~30-40 minutes

---

### 4. **vectorretriever.ipynb** - RAG & Vector Retrieval
**Focus**: Retrieval-Augmented Generation (RAG) and vector databases
- Vector database integration (Chroma, FAISS)
- Document chunking and embedding
- Similarity search and retrieval
- Combining retrieval with generation
- Building knowledge-grounded chatbots
- Advanced RAG patterns

**Key Technologies**:
- Sentence Transformers for embeddings
- Chroma for vector storage
- FAISS for similarity search
- Document loaders (PDF, Web, Wikipedia, arXiv)

**Duration**: ~50-60 minutes  
**Use Cases**:
- Document Q&A systems
- Knowledge base chatbots
- Research paper search engines

---

## 🔧 Requirements & Installation

### Prerequisites

- **Python**: 3.8 or higher (3.10+ recommended)
- **pip**: Package installer for Python
- **Git**: For cloning the repository
- **Jupyter**: For running notebooks
- **API Key**: Groq API key (free tier available)

### Installation Steps

#### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/GenAI_LangChain.git
cd GenAI_LangChain
```

#### 2. Create Virtual Environment (Recommended)

**Using venv:**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

**Using conda:**
```bash
conda create -n langchain-env python=3.10
conda activate langchain-env
```

#### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

#### 4. Set Up Environment Variables
```bash
cp .env.example .env
# Edit .env and add your API keys
```

#### 5. Launch Jupyter
```bash
jupyter notebook
```

## 🌍 Environment Setup

### Getting Your API Key

#### Groq API Key (Free)
1. Visit [Groq Console](https://console.groq.com)
2. Sign up or log in
3. Navigate to API Keys
4. Create a new API key
5. Copy and save securely

#### Other Potential API Keys (Optional)
- **OpenAI**: For GPT models
- **Anthropic**: For Claude models
- **HuggingFace**: For open-source model access

### Create `.env` File

Create a `.env` file in the project root:

```env
# Groq API Configuration
GROQ_API_KEY=your_groq_api_key_here

# Optional: Other LLM Providers
# OPENAI_API_KEY=your_openai_key_here
# ANTHROPIC_API_KEY=your_anthropic_key_here
# HUGGINGFACE_API_KEY=your_huggingface_key_here

# Application Settings
# DEBUG=true
```

**⚠️ Security Note**: 
- Never commit `.env` file to git
- Use `.env.example` as template
- Keep API keys confidential
- Rotate keys periodically

## 🚀 Getting Started

### Quick Start (5 minutes)

```python
# Basic example - Run in any cell
from langchain_groq import ChatGroq
from langchain_core.messages import HumanMessage
import os
from dotenv import load_dotenv

load_dotenv()
groq_api_key = os.getenv("GROQ_API_KEY")

# Initialize model
model = ChatGroq(model="Gemma2-9b-It", groq_api_key=groq_api_key)

# Get response
response = model.invoke([HumanMessage(content="Hello! What is LangChain?")])
print(response.content)
```

### Progressive Learning Path

1. **Beginner** (Day 1-2)
   - Start with `simplellmLCEL.ipynb`
   - Understand basic LLM invocations
   - Learn message structures

2. **Intermediate** (Day 3-5)
   - Study `chatbots.ipynb`
   - Implement message history
   - Build stateful applications

3. **Advanced** (Day 6-10)
   - Explore `conversationqa.ipynb`
   - Work with `vectorretriever.ipynb`
   - Implement RAG systems

## ✨ Features

- ✅ **Production-Ready Examples**: All notebooks follow best practices
- ✅ **Memory Management**: Efficient conversation history handling
- ✅ **Multiple LLM Support**: Easy to switch between providers
- ✅ **RAG Implementations**: Complete retrieval-augmented generation examples
- ✅ **Vector Search**: Integration with multiple vector databases
- ✅ **Prompt Engineering**: Advanced prompt template patterns
- ✅ **Session Management**: Multi-user conversation support
- ✅ **Token Optimization**: Context window management strategies
- ✅ **Well Documented**: Comprehensive comments and explanations
- ✅ **Educational Focus**: Suitable for teaching and learning

## 🔌 Project Modules

### Core Dependencies

| Module | Purpose | Version |
|--------|---------|---------|
| `langchain` | Core framework | Latest |
| `langchain_groq` | Groq API integration | Latest |
| `langchain_core` | Core primitives | Latest |
| `langchain_community` | Community integrations | Latest |
| `langchain_chroma` | Chroma vector DB | Latest |
| `python-dotenv` | Environment variables | ≥0.21.0 |

### Data Processing

| Module | Purpose |
|--------|---------|
| `pypdf` | PDF document parsing |
| `bs4` | Web scraping & HTML parsing |
| `pymupdf` | Advanced PDF handling |

### ML & Embeddings

| Module | Purpose |
|--------|---------|
| `sentence-transformers` | Text embeddings |
| `faiss-cpu` | Vector similarity search |
| `langchain_huggingface` | HuggingFace integration |

### Other Tools

| Module | Purpose |
|--------|---------|
| `arxiv` | Research paper access |
| `wikipedia` | Wikipedia integration |
| `streamlit` | Web UI framework |
| `langchain_ollama` | Local LLM support |

## 💡 Usage Examples

### Example 1: Simple Chatbot with Memory

```python
from langchain_groq import ChatGroq
from langchain_community.chat_message_histories import ChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

# Setup
model = ChatGroq(model="Gemma2-9b-It")
store = {}

def get_session_history(session_id):
    if session_id not in store:
        store[session_id] = ChatMessageHistory()
    return store[session_id]

with_memory = RunnableWithMessageHistory(model, get_session_history)
config = {"configurable": {"session_id": "user123"}}

# Use
response = with_memory.invoke(
    [HumanMessage(content="Hi, I'm Alice")],
    config=config
)
```

### Example 2: Prompt Template with Variables

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.messages import MessagesPlaceholder

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant. Answer in {language}."),
    MessagesPlaceholder(variable_name="messages")
])

chain = prompt | model
response = chain.invoke({
    "messages": [HumanMessage(content="Hello!")],
    "language": "Spanish"
})
```

### Example 3: Vector-Based Retrieval

See `vectorretriever.ipynb` for complete RAG examples with:
- Document loading and chunking
- Embedding generation
- Vector database storage
- Similarity search and retrieval

## 📖 Dependencies

### Complete Dependency List

See [requirements.txt](requirements.txt) for full list. Key categories:

**LangChain Ecosystem**:
- `langchain`, `langchain_core`, `langchain_community`
- `langchain_groq`, `langchain_huggingface`, `langchain_chroma`, `langchain_ollama`

**Data & ML**:
- `sentence-transformers`, `faiss-cpu`, `pypdf`, `bs4`, `pymupdf`

**APIs & Sources**:
- `arxiv`, `wikipedia`, `python-dotenv`

**UI & Utilities**:
- `streamlit` (optional for web interfaces)

### Installation Issues?

**Common Solutions**:
```bash
# Update pip
pip install --upgrade pip

# For specific version conflicts
pip install -r requirements.txt --no-cache-dir

# For FAISS issues on Windows
conda install faiss-cpu -c conda-forge
```

## 🤝 Contributing

Contributions are welcome! This is an educational project meant to grow with community input.

### How to Contribute

1. **Fork** the repository
2. **Create a branch**: `git checkout -b feature/your-feature`
3. **Add your improvements**:
   - New notebooks or examples
   - Documentation improvements
   - Bug fixes
   - Performance optimizations
4. **Test** your changes thoroughly
5. **Commit** with clear messages: `git commit -m "Add: description"`
6. **Push** to your branch: `git push origin feature/your-feature`
7. **Create a Pull Request** with description

### Guidelines

- Keep notebooks educational and well-commented
- Add docstrings and explanations
- Test all code
- Update documentation
- Follow existing code style

## 📄 License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file for details.

This means you can:
- ✅ Use this code for personal/commercial projects
- ✅ Modify and distribute
- ✅ Use with proprietary projects
- ⚠️ Must include license notice

## 🔗 Resources

### LangChain Documentation
- [Official Docs](https://python.langchain.com)
- [API Reference](https://api.python.langchain.com)
- [LangChain Templates](https://github.com/langchain-ai/langchain-starters)

### Learning Materials
- [LangChain YouTube Tutorials](https://www.youtube.com/@LangChain)
- [RAG Best Practices](https://python.langchain.com/docs/modules/data_connection/)
- [LCEL Guide](https://python.langchain.com/docs/expression_language/)

### Model Providers
- [Groq Console](https://console.groq.com)
- [Hugging Face Models](https://huggingface.co/models)
- [OpenAI API](https://openai.com/api/)

### Vector Databases
- [Chroma Docs](https://docs.trychroma.com)
- [FAISS Documentation](https://faiss.ai/)
- [Vector DB Comparison](https://www.datavalitai.com/vector-db-comparison)

### Additional Resources
- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [RAG Tutorial](https://lilianweng.github.io/posts/2023-04-27-finetuned-lms/)
- [LLM Papers & Research](https://github.com/Hannibal046/Awesome-LLM)

## ❓ FAQ

**Q: What's the difference between LLMs and LangChain?**  
A: LLMs (Large Language Models) are AI models; LangChain is a framework that makes it easy to build applications with them.

**Q: Do I need GPU for this project?**  
A: No, all examples run on CPU. GPU accelerates processing but isn't required.

**Q: Can I use different LLM providers?**  
A: Yes! LangChain supports ChatGPT, Claude, HuggingFace models, and more. Just change the model initialization.

**Q: Are my API keys safe in `.env`?**  
A: Yes, if you keep `.env` in `.gitignore`. Never commit it to git.

**Q: How do I handle large documents?**  
A: Use document chunking and embedding to break them into manageable pieces (see vectorretriever.ipynb).

## 🐛 Troubleshooting

**Issue**: "Module not found" error
```bash
# Solution
pip install -r requirements.txt --upgrade
```

**Issue**: "API Key not found"
```bash
# Solution: Check .env file and load_dotenv() call
from dotenv import load_dotenv
load_dotenv()
```

**Issue**: Out of memory with large documents
```python
# Solution: Use document chunking
from langchain.text_splitter import RecursiveCharacterTextSplitter
splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=100)
```

**Happy Learning! 🎓** Start with the first notebook and progress through the course. Don't hesitate to experiment and modify the examples for your use cases!
