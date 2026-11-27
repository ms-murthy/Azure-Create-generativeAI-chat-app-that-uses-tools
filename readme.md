# 🧭 Margie's Travel Assistant: A Generative AI Chat App That Uses Tools

> A tool-enabled generative AI chat app built with **Microsoft Foundry**, **GPT-5.2** and the **Azure OpenAI Responses API**. It uses **web search** for current information and **file search** over company brochures, a RAG pattern built on a vector store.

![Azure](https://img.shields.io/badge/Microsoft%20Foundry-0078D4?logo=microsoftazure&logoColor=white)
![OpenAI](https://img.shields.io/badge/GPT--5.2-412991?logo=openai&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Responses API](https://img.shields.io/badge/Responses%20API-Tools-success)

---

## 📌 Table of Contents

1. [Overview](#-overview)
2. [Architecture](#-architecture)
3. [Key Concepts](#-key-concepts)
4. [Tech Stack](#-tech-stack)
5. [Project Structure](#-project-structure)
6. [Prerequisites](#-prerequisites)
7. [Step-by-Step Implementation](#-step-by-step-implementation)
8. [Results](#-results)
9. [Code Walkthrough](#-code-walkthrough)
10. [Cost & Cleanup](#-cost--cleanup)
11. [Troubleshooting](#-troubleshooting)
12. [Key Learnings](#-key-learnings)
13. [References](#-references)

---

## 🎯 Overview

**Scenario:** Margie's Travel needs a travel assistant that can:

- answer questions about the company's own services (hotels, packages) from its **internal brochures**
- answer questions about **current events and destination information** from the **live web**

On its own, an LLM answers only from its training data. It gives generic answers about current events and knows nothing about private company documents. This project solves both problems by giving the model **tools**:

| Tool | Purpose | Knowledge source |
|------|---------|------------------|
| `web_search_preview` | Current public information (events, travel advice) | Live web |
| `file_search` | Company-specific information (hotels, services) | Vector store of PDF brochures |

The model decides **which tool to call** for each question. A single `responses.create()` call handles both.

---

## 🏗 Architecture

```text
┌──────────────┐     prompt      ┌──────────────────────────────┐
│  User (CLI)  │ ──────────────▶ │  tools-app.py (OpenAI SDK)   │
└──────────────┘ ◀────────────── │  Entra ID token auth         │
                   grounded       └──────────────┬───────────────┘
                   answer                        │ Responses API
                                                 ▼
                              ┌──────────────────────────────────┐
                              │   Microsoft Foundry: GPT-5.2     │
                              │   (decides which tool to call)   │
                              └───────┬───────────────────┬──────┘
                                      │                   │
                          file_search │                   │ web_search_preview
                                      ▼                   ▼
                     ┌───────────────────────┐   ┌──────────────────┐
                     │ Vector store:         │   │  Live web        │
                     │ "travel-brochures"    │   │  (current info)  │
                     │ 6 PDFs → chunked,     │   └──────────────────┘
                     │ embedded, indexed     │
                     └───────────────────────┘
```

Conversation state is kept across turns with `previous_response_id`, so follow-up questions keep their context. For example, "there" in a follow-up still refers to San Francisco.

---

## 🧠 Key Concepts

| Concept | Description |
|---------|-------------|
| **Microsoft Foundry Project** | Workspace that organizes models, resources, data and configuration for AI solutions. |
| **Tool-Enabled GenAI** | The model calls external capabilities when needed instead of relying only on training data. |
| **Grounding** | Giving the model reliable external context so answers are current, relevant and organization-specific. |
| **Web Search Tool** | Retrieves current public web information before the model generates a response. |
| **File Search Tool** | Searches uploaded files for relevant passages before the model responds. |
| **Vector Store** | Searchable container where files are processed, chunked, embedded and indexed for retrieval. |
| **Responses API** | Modern API for generating outputs, declaring tools and keeping conversation state (`previous_response_id`). |

---

## 🛠 Tech Stack

- **Microsoft Foundry** (Azure AI Foundry): project, model deployment, playground
- **Azure OpenAI**: GPT-5.2 (Global Standard deployment)
- **Responses API**: `file_search` and `web_search_preview` tools
- **OpenAI Python SDK**: client, vector stores, file batches
- **Azure Identity**: `DefaultAzureCredential` and `get_bearer_token_provider` (keyless Entra ID auth)
- **Azure CLI**: `az login`
- **Python 3.13**, **python-dotenv**, **Visual Studio Code**

---

## 📁 Project Structure

```text
tools-app/
├── brochures/                         # Margie's Travel PDF brochures (knowledge base)
│   ├── Dubai Brochure.pdf
│   ├── Las Vegas Brochure.pdf
│   ├── London Brochure.pdf
│   ├── Margies Travel Company Info.pdf
│   ├── New York Brochure.pdf
│   └── San Francisco Brochure.pdf
├── images/                            # Screenshots used in this README
├── .env.example                       # Configuration template (copy to .env)
├── .gitignore
├── requirements.txt                   # Python dependencies
├── tools-app.py                       # Main application
└── README.md
```

![Project folder structure](images/06-tools-app-folder-structure.png)

---

## ✅ Prerequisites

- An Azure subscription (Free or Paid) with the **Owner** or **Contributor** role
- **Visual Studio Code** with the Python extension
- **Python 3.13.x**. The lab was tested with 3.13.12; some dependencies may not be built for 3.14 yet.
- **Git**
- **Azure CLI** ([install guide](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli))

---

## 🚀 Step-by-Step Implementation

### 1. Create a Microsoft Foundry project

Create a new Foundry project with a Foundry resource, region, subscription and resource group. Keep **"Set up recommended resources"** turned on.

![Create the Microsoft Foundry project](images/01-create-foundry-project.png)

### 2. Deploy the GPT-5.2 model

In the **Model catalog**, search for `gpt-5.2`, review the model card (400K context window, Responses API support) and deploy it with the default settings.

![Model deployment](images/02-model-deployment.png)

### 3. Experiment with tools in the playground

Set the instructions:

```text
You are a travel assistant that provides information on travel services available from Margie's Travel.
```

**a) Without tools:** Ask *"What are some recommended tourist activities in New York next month?"* The answer is **generic** and based only on training data.

![Chat response without tool](images/03-chat-response-without-tool.png)

**b) With the `web_search` tool:** Add **Web search** under **Tools** and ask the same question. The answer is now **current and cited**, with specific December events and source links.

![Chat response with web search tool](images/04-chat-response-with-web-search.png)

### 4. Get the endpoint

On the Foundry project **Home** page, copy the **Azure OpenAI Endpoint**.

> ⚠️ Use the **Azure OpenAI endpoint**, not the project endpoint.

### 5. Get the application files from GitHub

In VS Code, open the command palette (`Ctrl+Shift+P`) and run **Git: Clone** with:

```text
https://github.com/k21academyuk/mslearn-ai-studio
```

![Get application files from GitHub](images/05-get-application-files-github.png)

Then open the folder `labfiles/tools/python/tools-app`.

### 6. Prepare the environment

```bash
# Create and activate a virtual environment (or use "Python: Select Interpreter" → Venv in VS Code)
python -m venv .venv
.venv\Scripts\activate            # Windows
# source .venv/bin/activate       # macOS / Linux

# Install dependencies
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set your values:

```ini
AZURE_OPENAI_ENDPOINT=https://<your-foundry-resource>.openai.azure.com/openai/v1/
MODEL_DEPLOYMENT=gpt-5.2
```

### 7. Write the code

**a) Initialize the OpenAI client with Entra ID (keyless) authentication**

![Create a client for the OpenAI API](images/07-create-openai-client.png)

**b) Create the vector store and upload the brochures**

![Create vector store and upload files](images/08-create-vector-store.png)

**c) Get a response using both tools**

![Get a response using tools](images/09-get-response-using-tools.png)

### 8. Sign in and run

```bash
az login            # add --tenant <tenant-id> if you have multiple tenants
python tools-app.py
```

---

## 📊 Results

### 🌐 Web search: *"What's happening in San Francisco next month?"*

The model called `web_search_preview` and returned **dated December 2026 events** (Let's Glow SF, Winter Walk, ZooLights, the Great Dickens Christmas Fair) with source links.

![Response from web search tool](images/10-response-web-search.png)

### 📄 File search: *"What hotels does Margie's Travel offer there?"*

The model called `file_search` on the vector store and returned the **two San Francisco hotels** from the company brochure: **The Lombard Hotel** (free parking) and **The Wharf Hotel** (continental breakfast). It resolved **"there"** from the previous turn.

![Response from file search tool](images/11-response-file-search.png)

### 🚪 Exit

Type `quit` to end the session.

![Exiting the program](images/12-exiting-the-program.png)

---

## 💻 Code Walkthrough

Full source: [`tools-app.py`](tools-app.py)

**Keyless authentication**

```python
token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default"
)
openai_client = OpenAI(base_url=azure_openai_endpoint, api_key=token_provider)
```

**Vector store for RAG**

```python
vector_store = openai_client.vector_stores.create(name="travel-brochures")
file_streams = [open(f, "rb") for f in glob.glob("brochures/*.pdf")]
file_batch = openai_client.vector_stores.file_batches.upload_and_poll(
    vector_store_id=vector_store.id, files=file_streams
)
```

**Multi-tool response with conversation state**

```python
response = openai_client.responses.create(
    model=model_deployment,
    instructions="...travel assistant for Margie's Travel...",
    input=input_text,
    previous_response_id=last_response_id,   # keeps conversation context
    tools=[
        {"type": "file_search", "vector_store_ids": [vector_store.id]},
        {"type": "web_search_preview"}
    ]
)
last_response_id = response.id
```

---

## 💰 Cost & Cleanup

**Estimated cost: about $0.03.** Charges come from model inference and the Foundry resources.

To avoid ongoing charges, delete the resources when you're done:

1. Go to the [Azure portal](https://portal.azure.com) and open **Resource groups**.
2. Select the resource group created for this project.
3. Click **Delete resource group**, enter its name, and confirm.

---

## 🧯 Troubleshooting

| Issue | Fix |
|-------|-----|
| `No PDF files found in the brochures folder!` | Run the app from the `tools-app` folder so `brochures/*.pdf` resolves. |
| Authentication or 401 errors | Run `az login` (with `--tenant` if needed) and confirm the subscription that contains your Foundry resource. |
| 404 or "deployment not found" | Check that `MODEL_DEPLOYMENT` matches your deployment name exactly. |
| Wrong endpoint | Use the **Azure OpenAI endpoint**, not the project endpoint. |
| Dependency build errors | Use **Python 3.13.x** instead of 3.14. |
| Scripts blocked in the VS Code terminal (Windows) | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. |

---

## 💡 Key Learnings

1. **Grounding beats model memory.** Tools turn a plausible answer into one you can check.
2. **RAG can be lightweight.** A managed vector store and `file_search` give you retrieval in a few lines of code.
3. **Internal and external knowledge together.** Most enterprise assistants need both private documents and the live web.
4. **Keyless authentication.** Entra ID with `DefaultAzureCredential` is more secure than API keys.
5. **Stateful conversations.** `previous_response_id` makes multi-turn follow-ups work without managing history manually.
6. **Cost discipline.** Clean up cloud resources as soon as you're done experimenting.

---

## 📚 References

- [Microsoft Foundry](https://azure.microsoft.com/en-us/products/ai-foundry)
- [Create a project in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/create-projects)
- [Web search with the Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/web-search)
- [Vector stores for file search](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/vector-stores)
- [File search tool](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/file-search)
- [Use the Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses)
- [Azure OpenAI v1 API lifecycle](https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle)
- [Azure Identity client library for Python](https://learn.microsoft.com/en-us/python/api/overview/azure/identity-readme)
- [Authenticate with the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli)
- [Microsoft Learn lab: mslearn-ai-studio](https://microsoftlearning.github.io/mslearn-ai-studio/)

---

## 🙏 Acknowledgements

This project was completed as part of a hands-on lab by **K21Academy**, based on the Microsoft Learn *mslearn-ai-studio* exercises.

---

### 👤 Author

**[Your Name]**, AI/ML Engineer
🔗 [LinkedIn](https://www.linkedin.com/in/mmurthy25) · 💻 [GitHub](https://github.com/ms-murthy)

⭐ If you found this project useful, consider giving it a star!
