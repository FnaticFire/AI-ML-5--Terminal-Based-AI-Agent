Igris — Terminal-Based AI Agent with Groq and LangChain

Igris is a modular, terminal-based AI agent powered by Groq’s ultra-fast LLM inference and LangChain’s agent framework. It combines conversational intelligence with actionable skills such as semantic memory retrieval, file operations, secure terminal execution, and mathematical reasoning.

This project transforms a passive chatbot into an autonomous AI agent capable of interacting with its environment.

Features
Core Capabilities

Groq LLM integration using llama3-8b-8192

LangChain agent architecture

Conversational memory using FAISS vector database

Semantic memory retrieval

Modular skill-based execution system

Persistent memory storage

Skills Implemented
MemorySearch

Searches past conversations using semantic similarity via FAISS.

Enables contextual awareness and intelligent recall.

SafeTerminal

Executes whitelisted system commands securely.

Supported commands:

dir

ls

whoami

date

echo

Provides controlled system interaction.

Calculator

Evaluates mathematical expressions.

Examples:

25 * 4

100 / 5

Enhances reasoning capability.

ReadFile

Reads contents of local files.

Useful for accessing external knowledge.

WriteFile

Creates and writes to files.

Enables automation and persistent storage.

SystemInfo

Retrieves system environment information.

Provides OS and processor details.

Architecture Overview

User Input
→ Groq LLM
→ LangChain Agent
→ Skill Selection
→ Skill Execution
→ Response

Memory is stored using FAISS vector store and retrieved using semantic similarity.

Project Structure
AI-ML-5--Terminal-Based-AI-Agent/
│
├── Igris.py
├── skills.py
├── igris_memory.index/
├── igris_docs.pkl
├── README.md
└── LICENSE
Installation
Step 1: Clone repository
git clone https://github.com/FnaticFire/AI-ML-5--Terminal-Based-AI-Agent.git
cd AI-ML-5--Terminal-Based-AI-Agent
Step 2: Install dependencies
pip install langchain langchain-groq faiss-cpu sentence-transformers
Setup Groq API Key

Get API key from:

https://console.groq.com/keys

Set environment variable:

Windows PowerShell:

$env:GROQ_API_KEY="your_api_key_here"

Linux/Mac:

export GROQ_API_KEY="your_api_key_here"
Running the Agent
python Igris.py
Example Commands

Memory Search:

Your Majesty: what did I say about startup

Calculator:

Your Majesty: calculate 50 * 10

System Info:

Your Majesty: show system info

File Write:

Your Majesty: write file test.txt:Hello World

File Read:

Your Majesty: read file test.txt

Terminal:

Your Majesty: whoami
Technical Stack

Groq LLM API

LangChain

FAISS vector database

HuggingFace sentence transformers

Python

Key Improvements Over Original Implementation

Migrated from ConversationalRetrievalChain to full agent architecture

Added modular skill framework

Implemented semantic memory retrieval skill

Added secure terminal interaction

Added file automation capabilities

Improved agent autonomy and functionality

Use Cases

Autonomous AI assistants

Developer productivity tools

Conversational agents with memory

Terminal automation agents

AI experimentation and research

Competition Submission

This implementation fulfills the requirement to enhance the Groq LangChain chatbot with modular skills and autonomous agent capabilities.

License

This project is licensed under the MIT License.
