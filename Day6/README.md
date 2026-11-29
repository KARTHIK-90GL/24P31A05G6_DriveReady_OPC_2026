# 🤖 LangGraph Tool-Calling Chatbot - Task 6

A stateful conversational AI agent built with **LangGraph**, **LangChain**, and **Groq** (`openai/gpt-oss-120b`). The agent uses a cyclic state graph with conditional tool routing to answer general queries directly or fetch external knowledge via **Wikipedia** (with **ArXiv** wrapper support included).

## ✨ Features

* **Stateful Graph Architecture:** Built using LangGraph's `StateGraph` and `add_messages` reducer to track conversation state across turns.
* **Dynamic Tool Routing:** Uses `tools_condition` and `ToolNode` to let the LLM decide whether to respond directly or invoke external search tools (`WikipediaQueryRun`).
* **External Knowledge Wrappers:** Configured with `WikipediaAPIWrapper` and `ArxivAPIWrapper` (capped at `top_k_results=1` and `doc_content_chars_max=300` for concise context).
* **Graph Visualization:** Renders the compiled LangGraph workflow as a Mermaid PNG diagram inside Jupyter/Colab.
* **Python Compatibility Shim:** Includes a fallback `cgi` module shim to ensure `feedparser` (used by `arxiv`) runs cleanly on Python 3.13+.

## 🛠️ Tech Stack

* **Agent Orchestration:** `langgraph`, `langchain`, `langchain-core`, `langsmith`
* **LLM Inference:** `langchain-groq` (`openai/gpt-oss-120b`)
* **External Tools:** `langchain-community`, `wikipedia`, `arxiv`

## 🚀 Getting Started (Google Colab)

### 1. Prerequisites

1. **Groq API Key:** Obtain an API key from the [Groq Console](https://console.groq.com/).
2. **Colab Secrets:** Open your Colab notebook, click the **🔑 Secrets** icon in the left sidebar, and add:
   * **Name:** `GROQ_API_KEY`
   * **Value:** `<your-groq-api-key>`
   * Enable **Notebook access**.

### 2. Installation

Run the installation cells in the notebook to install the required libraries:

```bash
pip install langgraph langsmith langchain langchain_groq langchain_community
pip install wikipedia "arxiv<2.0.0"
```

## 🗂️ Graph Architecture & Workflow

The compiled LangGraph workflow follows a cyclic tool-calling loop:

1. **`START` → `chatbot`:** User messages enter the `chatbot` node, where `ChatGroq` (`openai/gpt-oss-120b`) bound with `tools=[wiki_tool]` processes the conversation state.
2. **Conditional Edge (`tools_condition`):**
   * If the LLM generates a tool call, execution routes to the **`tools`** node (`ToolNode`).
   * If no tool call is needed, execution routes directly to **`END`**.
3. **`tools` → `chatbot`:** Tool outputs are appended to `State["messages"]` and passed back to `chatbot` to formulate the final response.

## 💬 Example Usage

```python
user_input = "Hi there!, My name is Sudheer"

events = graph.stream(
    {"messages": [("user", user_input)]},
    stream_mode="values"
)

for event in events:
    event["messages"][-1].pretty_print()
```

### Sample Outputs

* **Conversational Query (`"Hi there!, My name is Sudheer"`):** Responds directly without triggering external tools.
* **Knowledge Query (`"what is RAG."`):** Streams structured explanations covering Retriever/Generator components, workflows, and variants.
* **Direct Tool Invocation (`wiki_tool.invoke("who is virat kohli")`):** Fetches summary metadata directly from Wikipedia.
