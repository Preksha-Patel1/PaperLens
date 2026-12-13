# PaperLens 📄
### A Configurable LLM-Powered Research Paper Explanation System

PaperLens is a Python-based Generative AI application designed to simplify the understanding of research papers using Large Language Models (LLMs).

The application integrates Google's Gemini model with LangChain to generate research paper explanations based on configurable user preferences, including explanation style and response length.

Rather than using a fixed prompt, PaperLens implements a parameterized prompt template that dynamically adapts the instructions sent to the language model according to user selections.

The project explores the practical integration of LLMs into application workflows, with a focus on prompt engineering, model configuration, and structured interaction between application components.

---

## 🎯 Project Overview

Research papers frequently contain complex terminology, mathematical formulations, and technical explanations that can make them difficult to approach.

PaperLens provides a simple interface through which users can customize how selected research papers are explained.

The application allows users to control three parameters:

| Parameter | Available Options |
|---|---|
| Research Paper | Four predefined research papers |
| Explanation Style | Beginner-Friendly, Technical, Code-Oriented, Mathematical |
| Explanation Length | Short, Medium, Long |

Based on these selections, the application constructs a customized prompt and sends it to Google's Gemini model to generate the response.

## ✨ Key Features

- **Configurable Prompting:** Dynamically constructs prompts using user-selected parameters.
- **LLM Integration:** Integrates Google's Gemini model using LangChain.
- **Multiple Explanation Styles:** Adapts the generated explanation to different levels of technical depth.
- **Response Length Control:** Allows users to specify the desired response length.
- **External Prompt Management:** Separates prompt configuration from application logic using JSON.
- **Interactive Application:** Provides a Streamlit-based interface for user interaction.
- **Model Configuration:** Supports temperature, request timeout, and retry configuration.

## 🏗️ System Architecture

PaperLens follows a simple modular LLM application architecture.

```text
                  USER
                    |
                    v
          +--------------------+
          |  Streamlit UI      |
          |                    |
          | Paper Selection    |
          | Explanation Style  |
          | Response Length    |
          +--------------------+
                    |
                    v
          +--------------------+
          |  Input Parameters  |
          +--------------------+
                    |
                    v
          +--------------------+
          |  Prompt Template   |
          |   (template.json)  |
          +--------------------+
                    |
                    v
          +--------------------+
          |  LangChain LCEL    |
          |                    |
          |  Prompt | Model    |
          +--------------------+
                    |
                    v
          +--------------------+
          |   Google Gemini    |
          |       LLM          |
          +--------------------+
                    |
                    v
          +--------------------+
          |  Generated Output  |
          +--------------------+
                    |
                    v
          +--------------------+
          |  Streamlit Display |
          +--------------------+
```

### Processing Workflow

1. The user selects a research paper from the predefined collection.
2. The user configures the explanation style and response length.
3. Streamlit captures the selected parameters.
4. LangChain loads and formats the external JSON prompt template.
5. LCEL connects the formatted prompt with the configured Gemini model.
6. The `invoke()` method executes the chain and obtains the model response.
7. Streamlit renders the generated explanation.

## 🧠 Technical Concepts & Implementation

This project focuses on several important concepts involved in developing LLM-powered applications.

### 1. Large Language Models (LLMs)

- Understanding pretrained language models.
- Model inference through API integration.
- How LLMs process instructions and generate text.
- Model configuration and generation parameters.

### 2. Prompt Engineering

- Designing structured prompts.
- Parameterized prompt templates.
- Dynamic prompt construction.
- Controlling response characteristics through instructions.
- Separating prompt design from application logic.

### 3. LangChain Framework

- `ChatGoogleGenerativeAI` for model integration.
- `load_prompt()` for loading external prompt templates.
- LangChain Expression Language (LCEL).
- Sequential component composition using the pipe operator (`|`).
- Chain execution using `invoke()`.

### 4. Model Configuration

- Temperature and response variability.
- Request timeout configuration.
- Retry mechanisms for handling temporary request failures.

### 5. Application Engineering

- Streamlit-based application development.
- User input handling and event-driven execution.
- Environment variable management.
- Dependency management using Python virtual environments.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| LLM Provider | Google Gemini |
| LLM Framework | LangChain |
| Model Integration | langchain-google-genai |
| Interface | Streamlit |
| Prompt Configuration | JSON |
| Environment Management | python-dotenv |

## 📂 Project Structure

```text
PaperLens/
│
├── prompt_ui.py       # Application entry point and UI
├── template.json      # External prompt configuration
├── requirements.txt   # Python dependencies
├── .gitignore         # Git exclusions
└── README.md
```

## ⚙️ Setup and Execution

### Prerequisites

- Python 3.10+
- Google Gemini API key
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Preksha-Patel1/PaperLens.git
cd PaperLens
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
GOOGLE_API_KEY=your_api_key_here
```

Generate an API key through [Google AI Studio](https://aistudio.google.com/apikey).

### 5. Launch the Application

```bash
streamlit run prompt_ui.py
```

## 📚 Learning Outcomes

Through PaperLens, I explored the practical integration of pretrained language models into Python applications.

Key areas of implementation and learning include:

- Understanding the architecture of a basic LLM-powered application.
- Integrating Google's Gemini model through LangChain.
- Designing and managing reusable prompt templates.
- Understanding LCEL and component composition.
- Configuring model inference parameters.
- Connecting user interfaces with AI-powered backend workflows.

The project emphasizes understanding the underlying components and their interactions rather than simply building an application around an API.

---



---

*Building a strong foundation in Generative AI, one concept at a time.*
