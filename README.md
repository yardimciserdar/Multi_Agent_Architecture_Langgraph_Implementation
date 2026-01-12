# Multi-Agent Architecture with LangGraph

This project demonstrates a robust multi-agent workflow implemented using [LangGraph](https://langchain-ai.github.io/langgraph/). It features a **Supervisor** agent that orchestrates tasks among specialized worker agents to solve complex queries involving research, coding, and validation.

## 🚀 Overview

The system uses a hierarchical state graph where a Supervisor node acts as the traffic controller. Based on the user's input, the Supervisor routes the request to the most appropriate worker. The workers perform their specific tasks and report back. The flow continues until the final output meets the validation criteria.

### 🤖 Agents

1.  **Supervisor:** The main orchestrator. It uses an LLM (GPT-4) to decide which worker to call next or if the task is finished.
2.  **Researcher:** Equipped with the [Tavily Search API](https://tavily.com/), this agent gathers up-to-date information from the web.
3.  **Coder:** A specialized agent capable of generating and executing Python code to solve computational problems or process data.
4.  **Validator:** Reviews the outputs from other agents to ensure accuracy and relevance before delivering the final response to the user.

## 🛠️ Tech Stack

-   **[LangChain](https://www.langchain.com/):** Framework for building LLM applications.
-   **[LangGraph](https://langchain-ai.github.io/langgraph/):** For building stateful, multi-agent applications with cyclic graph structures.
-   **[OpenAI API](https://openai.com/):** Powers the LLM intelligence (GPT-4).
-   **[Tavily API](https://tavily.com/):** Provides search capabilities for the Researcher agent.

## 📋 Prerequisites

Before running the notebook, ensure you have the following keys:

-   **OpenAI API Key**
-   **Tavily API Key**

## 📦 Installation

1.  Clone this repository:
    ```bash
    git clone <repository-url>
    ```
2.  Install the required Python packages:
    ```bash
    pip install langchain langgraph langchain_openai tavily-python pandas matplotlib
    ```

## 🏃‍♂️ Usage

1.  Open the Jupyter Notebook:
    ```bash
    jupyter notebook 1_Multi_Agent_Architecture_Langgraph_Implementation.ipynb
    ```
2.  Insert your API keys when prompted or set them as environment variables (`OPENAI_API_KEY`, `TAVILY_API_KEY`).
3.  Run the cells to initialize the graph and agents.
4.  Input your query at the end to see the multi-agent system in action.

## 🔄 Workflow

```mermaid
graph TD
    User([User Input]) --> Supervisor{Supervisor}
    Supervisor -->|Research Needed| Researcher[Researcher Agent]
    Supervisor -->|Coding Needed| Coder[Coder Agent]
    Supervisor -->|Validation Needed| Validator[Validator Agent]
    Researcher --> Supervisor
    Coder --> Supervisor
    Validator -->|Approved| End([End])
    Validator -->|Revisions Needed| Supervisor
```

## 📝 Example Queries

-   "What is the difference between the stock price of Apple in 2021 and 2023?" (Triggers Researcher + Coder)
-   "Research the impact of climate change on agriculture in Southeast Asia." (Triggers Researcher)
-   "Count the number of 'A's in the string 'AVYGABAAHKJHDAAAAUHBU'." (Triggers Coder)
