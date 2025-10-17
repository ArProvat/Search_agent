
# 🧠 LangGraph Smart Search Agent with Memory

A powerful conversational agent built using **LangGraph** (on top of LangChain) that leverages a **Hugging Face Large Language Model (LLM)** for reasoning and a **Tavily Search API** tool for fetching up-to-date, real-time information. The agent uses `MemorySaver` to maintain chat history across sessions, providing a contextual and coherent conversational experience.

## ✨ Features

  * **Real-time Search:** Utilizes the `TavilySearch` tool to perform web searches and provide current information, such as stock prices or recent news.
  * **Conversational Memory:** Implements a `MemorySaver` checkpointing mechanism to maintain conversation history across multiple turns using unique session IDs (`thread_id`).
  * **LLM for Reasoning:** Employs an LLM hosted via the Hugging Face Hub (specifically `openai/gpt-oss-20b` in the notebook) for intelligent decision-making, tool-use planning, and final answer generation.
  * **Gradio Web Interface:** Includes a simple and intuitive web interface built with **Gradio** for easy interaction with the agent in a chat format.
  * **LangGraph for Orchestration:** Uses the `create_react_agent` prebuilt graph from **LangGraph** to seamlessly integrate the LLM, tools, and memory into a robust state machine (ReAct pattern).

-----

## 🛠️ Setup

### Prerequisites

You'll need a Google Colab or local Python environment capable of running Jupyter Notebooks.

### API Keys

This project requires two API keys, which should be set as environment variables (or stored securely in a Colab/Jupyter environment):

1.  **Hugging Face API Token:**
      * Used to access the hosted LLM (`openai/gpt-oss-20b`).
      * Environment variable: `HUGGINGFACEHUB_API_TOKEN`
2.  **Tavily API Key:**
      * Used by the `TavilySearch` tool for real-time web searches.
      * Environment variable: `TAVILY_API_KEY`

-----

## 💻 Installation

Clone this repository and install the necessary Python packages.

```bash
# Install core LangChain/LangGraph packages
!pip install langchain langchain-huggingface huggingface-hub langchain-community langgraph --q

# Install DuckDuckGo (used for a test), Tavily, and Gradio
%pip install -qU duckduckgo-search langchain-tavily
!pip install -U ddgs -q
!pip install gradio --q
```

-----

## 🚀 Running the Agent

The agent is designed to be run within a Jupyter/Colab notebook (`Search_agent.ipynb`). The key steps are:

### 1\. Configure Environment

Ensure your API keys are set up. The provided notebook code assumes keys are retrieved from the Colab secret manager:

```python
from google.colab import userdata
import os

# Set API keys from secrets
os.environ['TAVILY_API_KEY'] = userdata.get('TAVILY_API_KEY')
os.environ['HUGGINGFACEHUB_API_TOKEN'] = userdata.get('HUGGINGFACEHUB_API_TOKEN')
```

### 2\. Initialize Components

Instantiate the LLM (using `HuggingFaceEndpoint` and wrapping it in `ChatHuggingFace`), the search tool (`TavilySearch`), and the memory checkpointer (`MemorySaver`).

```python
from langchain_huggingface import HuggingFaceEndpoint, ChatHuggingFace
# ... (LLM setup)
llm = HuggingFaceEndpoint(repo_id='openai/gpt-oss-20b', ...)
model = ChatHuggingFace(llm=llm)

from langchain_tavily import TavilySearch
search_1 = TavilySearch(max_results=5, topic="general")
tools = [search_1]

from langgraph.checkpoint.memory import MemorySaver
memory = MemorySaver()
```

### 3\. Create LangGraph Agent

Use the prebuilt agent factory to create the reactive agent executor.

```python
from langgraph.prebuilt import create_react_agent
agent_executor = create_react_agent(model, tools, checkpointer=memory)
```

### 4\. Launch the Gradio Interface

Execute the final cell to launch the web chat interface. This interface uses a **unique `session_id`** (`thread_id`) for each conversation, which the `MemorySaver` uses to load and save the chat history.

```python
import gradio as gr
from langchain.schema import HumanMessage, AIMessage
import uuid
# ... (chat_with_agent function and gr.Blocks setup)

if __name__ == "__main__":
    demo.launch()
```

Once launched, you can interact with the agent via the Gradio interface:

  * Ask a question requiring current knowledge (e.g., "What is the stock price of Apple?")
  * The agent will use the `tavily_search` tool to find the answer.
  * The **"New Session (Clear Memory)"** button will generate a new unique `thread_id`, effectively starting a fresh conversation without memory.

-----

## ⚙️ Agent Architecture

The agent follows the **ReAct (Reasoning and Acting)** pattern, orchestrated by **LangGraph**:

1.  **User Input** (`HumanMessage`) is received.
2.  The input is passed to the **LLM**.
3.  The LLM decides one of two paths:
      * **Direct Answer:** If it can answer the query from its internal knowledge, it generates an `AIMessage`.
      * **Tool Use (Action):** If the query requires external, up-to-date information (e.g., stock price), it outputs a `ToolCall` for `tavily_search`.
4.  The **Tool** (`TavilySearch`) executes the search and returns a `ToolMessage` (search results) to the LLM.
5.  The LLM takes the search results and uses them to formulate the final, coherent **Answer** (`AIMessage`) for the user.
6.  The **Memory** (`MemorySaver`) ensures all messages are saved against the `thread_id` so the conversation state is preserved for the next turn.

 

## 📞 Contact

[Md.Abdur Rahman] - provatar0@gmail.com 

