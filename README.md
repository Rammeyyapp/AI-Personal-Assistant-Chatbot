# Personal AI Agent – Autonomous Assistant with MCP Tool Orchestration

An intelligent, locally operated AI personal assistant designed to execute real-world tasks through natural language instructions.

The system combines Large Language Models (LLMs), agent orchestration, Model Context Protocol (MCP), and external API integrations to transform conversational requests into executable actions.

Instead of functioning as a conventional chatbot, the assistant understands user intent, determines the appropriate action, invokes relevant tools, processes their responses, and delivers results through natural language.

---

## 📑 Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Key Features](#2-key-features)
- [3. Agent Architecture](#3-agent-architecture)
- [4. MCP Server and Tool Integration](#4-mcp-server-and-tool-integration)
- [5. Technology Stack](#5-technology-stack)
- [6. My Contributions](#6-my-contributions)
- [7. Installation and Setup](#9-installation-and-setup)

---

## 1. Project Overview

The Personal AI Agent is designed to bridge the gap between conversational AI and real-world task execution.

Users can interact with the assistant using natural language to perform operations such as publishing content on LinkedIn, searching for train availability, retrieving real-time weather information, and asking general questions.

The system follows an agent-based architecture where LLMs interpret requests, determine the appropriate execution strategy, and interact with external tools through MCP.

### Core Design Principles

- **Agentic Execution:** Move beyond generating text responses to performing meaningful actions.
- **Tool Orchestration:** Dynamically select and invoke tools based on user intent.
- **Modular Integration:** Use MCP to expose capabilities through a standardized tool interface.
- **Local Intelligence:** Leverage locally hosted open-source LLMs through Ollama.
- **Extensibility:** Support additional tools and integrations without redesigning the entire assistant.

---

## 2. Key Features

### 💬 Intelligent Conversational Assistant

- Understands natural language instructions.
- Handles general questions and conversational queries.
- Determines whether a request requires a tool or a direct conversational response.
- Uses LLM-based reasoning to interpret user intent.

### 🔗 LinkedIn Content Publishing

- Accepts content publishing instructions through natural language.
- Uses tool calling to trigger the LinkedIn publishing functionality.
- Enables users to publish content directly to LinkedIn through the assistant.

### 🚆 Train Availability Search

- Accepts train-search requests through conversational input.
- Retrieves train-related information using an external integration.
- Converts the retrieved information into understandable responses.

### 🌦️ Real-Time Weather Updates

- Understands weather-related queries.
- Retrieves weather information using an external weather integration.
- Provides weather updates through natural language responses.

### 🧠 LLM-Based Agent Orchestration

- Interprets user requests.
- Determines whether external tools are required.
- Selects appropriate tools based on the request.
- Processes tool responses and generates contextual answers.
- Coordinates interactions between the LLM and MCP tools.

### 🔌 MCP-Based Tool Integration

- Provides a centralized MCP server for tool integrations.
- Exposes external functionalities through structured tool definitions.
- Separates tool implementation from conversational reasoning.
- Supports modular expansion of assistant capabilities.

---

## 3. Agent Architecture

The application uses an LLM-driven agent architecture with a dedicated orchestration layer and MCP-based tool integration.

A dual-LLM approach is documented in the project:

| Component | Model | Responsibility |
|---|---|---|
| Intent Classification | Phi-3 Mini | Quickly identifies whether a request requires a tool or a conversational response. |
| Agent Reasoning | Llama 3.1 | Handles complex reasoning, planning and structured tool-call generation. |

Ollama provides the local model execution environment.

### Architecture Diagram

```mermaid
flowchart LR
    A[User] --> B[Chat Interface]
    B --> C[Agent Backend]

    C --> D[Intent Classification]
    D --> E[Phi-3 Mini]

    E --> F{Request Type}

    F -->|General Query| G[LLM Response]
    F -->|Tool Required| H[Agent Reasoning]

    H --> I[Llama 3.1]
    I --> J[Tool Selection and Calling]

    J --> K[MCP Server]

    K --> L[LinkedIn Publishing]
    K --> M[Train Search]
    K --> N[Weather Information]

    L --> O[Tool Response]
    M --> O
    N --> O

    O --> P[Response Processing]
    G --> Q[Final Response]
    P --> Q

    Q --> B
```

---

## 4. MCP Server and Tool Integration

The Model Context Protocol (MCP) provides a standardized mechanism for connecting the AI agent with external functionalities.

The MCP server acts as the tool integration layer between the agent and external services.

### Integrated Capabilities

| Tool | Functionality |
|---|---|
| LinkedIn Publishing | Publishes user-provided content directly to LinkedIn. |
| Train Search | Searches for available trains based on user requirements. |
| Weather | Retrieves real-time weather information. |

### Tool Execution Workflow

1. The user submits a natural language request.
2. The agent interprets the request and identifies the required capability.
3. The LLM determines the appropriate tool.
4. The agent invokes the corresponding MCP tool.
5. The MCP server executes the associated functionality.
6. The tool returns its execution result.
7. The agent processes the result and generates a natural language response.

This architecture separates reasoning from execution, making it easier to introduce additional integrations.

---

## 5. Technology Stack

### Programming Language and Backend

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Uvicorn](https://img.shields.io/badge/Uvicorn-4051B5?style=for-the-badge)

### AI and Agent Development

![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge)
![Llama](https://img.shields.io/badge/Llama_3.1-0467DF?style=for-the-badge)
![Phi](https://img.shields.io/badge/Phi--3_Mini-0078D4?style=for-the-badge)
![LLM](https://img.shields.io/badge/Large_Language_Models-8A2BE2?style=for-the-badge)

### Agent Communication and Validation

![MCP](https://img.shields.io/badge/Model_Context_Protocol-6A5ACD?style=for-the-badge)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)

### Development Tools

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 6. My Contributions

I was responsible for the complete development and implementation of the agent orchestration layer and MCP-based tool integration.

My contributions covered the core AI engineering components that enable the assistant to understand requests, select tools, execute actions, and generate responses.

### 1. MCP Server Development

- Designed, developed and managed the complete MCP server.
- Implemented the tool integration layer for exposing external functionalities to the AI agent.
- Developed the tool execution workflows for the integrated capabilities.
- Managed communication between the agent and the external tools.

### 2. Tool Integration and Functionalities

Independently implemented the following assistant capabilities:

- **LinkedIn Integration:** Implemented the functionality to publish content directly to LinkedIn through natural language instructions.
- **Train Search Integration:** Implemented the functionality to search for available trains.
- **Weather Integration:** Implemented real-time weather information retrieval.
- **Conversational Intelligence:** Implemented the handling of general queries through LLM-based responses.

### 3. Agent Orchestration

- Developed the agent orchestration workflow.
- Implemented the decision-making flow between conversational responses and tool execution.
- Managed the interaction between LLMs, tool definitions, MCP server and external integrations.
- Implemented the tool-calling functionality that connects natural language instructions with executable operations.

### 4. LLM Development and Fine-Tuning

- Worked on LLM fine-tuning to improve model behaviour for the assistant's requirements.
- Integrated LLMs into the agent execution workflow.
- Implemented the model interaction and structured tool-calling mechanisms.
- Worked on coordinating multiple LLMs for different stages of request processing.

### 5. Application Development

- Contributed to the overall application architecture and development.
- Implemented the core AI application workflow.
- Integrated the agent orchestration layer with the application components.
- Managed the end-to-end flow from user requests to tool execution and final responses.

**Contribution Summary:** My primary ownership covered the MCP server, agent orchestration, LLM fine-tuning, tool-calling implementation, and the LinkedIn, train-search, weather, and general-query functionalities.

---

## 7. Installation and Setup

### Prerequisites

- Python 3.10+
- pip
- Ollama
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Thivyan12/AI-Personal-Assistant-Chatbot.git
```

### 2. Navigate to the Project

```bash
cd AI-Personal-Assistant-Chatbot
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Install Ollama Models

Install Ollama and retrieve the models used by the documented agent architecture:

```bash
ollama pull llama3.1
ollama pull phi3:mini
```

Ollama provides a local model execution environment.

### 6. Configure Integrations

Configure the required external service credentials and integration settings using environment variables or the relevant configuration files.

Do not commit API keys, access tokens, passwords, or other sensitive credentials to the repository.

### 7. Run the Application

Start the MCP server and application components using their configured entry points.

The exact launch commands depend on the corresponding client, server and MCP integration configuration in the project.

---

## 👨‍💻 Contributors

This project was developed collaboratively.

- **[Thivyan KS](https://github.com/Thivyan12)** – MCP server development, agent orchestration, LLM fine-tuning, tool calling, LinkedIn publishing, train search, weather integration and application development.
- **[Rammeiyyapp](https://github.com/Rammeyyapp)** – Original repository owner and collaborator.

---

<p align="center">
  <b>Built with Python, LLMs, and MCP.</b>
  <br>
  Developed by <a href="https://github.com/Thivyan12">Thivyan KS</a>
</p>
