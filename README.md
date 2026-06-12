# LangChain Agent Chatbot with Gemini

## Overview
This project demonstrates a simple AI agent built using LangChain, LangGraph, and Google's Gemini model.

The chatbot:
- Uses Gemini 2.5 Flash via Google Generative AI
- Creates an agent using LangChain
- Includes a custom search tool
- Maintains conversation state with LangGraph's InMemorySaver
- Supports multi-turn conversations through a terminal loop

## Technologies Used

- LangChain
- LangGraph
- Google Gemini API
- Python

## Installation

Install required packages:

```bash
pip install -U langchain
pip install -U langchain-google-genai
```

## API Key Setup

Store your Gemini API key in Google Colab Secrets:

```python
from google.colab import userdata
api_key = userdata.get("GEMINI_API")
```

## Project Workflow

1. Load Gemini API key.
2. Initialize Gemini 2.5 Flash model.
3. Create a custom search tool.
4. Create a LangChain agent.
5. Enable memory using InMemorySaver.
6. Accept user queries in a loop.
7. Agent responds until user enters `End`.

## Main Components

### LLM Initialization

```python
LLM = ChatGoogleGenerativeAI(
    model="gemini-2.5-flash",
    api_key=userdata.get("GEMINI_API")
)
```

### Custom Tool

```python
@tool
def search(query: str) -> str:
    return f"Simulated results for: {query}"
```

### Agent Creation

```python
agent = create_agent(
    model=LLM,
    tools=[search],
    checkpointer=InMemorySaver(),
)
```

## Running

Execute the notebook cells and start chatting:

```text
Enter your query:
```

Type:

```text
End
```

to stop the chatbot.

## Files

- Langchain.ipynb — Complete notebook implementation
- README.md — Project documentation

## Future Improvements

- Replace simulated search with real web search
- Add multiple tools
- Store chat history in a database
- Build a Streamlit or Gradio UI
- Add Retrieval-Augmented Generation (RAG)

## License

Educational and learning purposes.
