![LangChain Academy](https://cdn.prod.website-files.com/65b8cd72835ceeacd4449a53/66e9eba1020525eea7873f96_LCA-big-green%20(2).svg)

## Introduction

Welcome to LangChain Academy, Introduction to LangGraph! 
This is a growing set of modules focused on foundational concepts within the LangChain ecosystem. 
Module 0 is basic setup and Modules 1 - 5 focus on building in LangGraph, progressively adding more advanced themes.  Module 6 addresses deploying your agents. 
In each module folder, you'll see a set of notebooks. A link to the LangChain Academy lesson is at the top of each notebook to guide you through the topic. Each module also has a `studio` subdirectory, with a set of relevant graphs that we will explore using the LangGraph API and Studio.

## Modules Overview

- **[Module 0: Setup & Basics](./module-0/basics.ipynb)** - Verify your environment and API keys, and test basic LangChain chat models (`ChatOpenAI`) and web search (`TavilySearch`).
- **[Module 1: Foundations](./module-1/README.md)** - Core LangGraph building blocks: state, nodes, edges, LLM chains (`MessagesState` and `add_messages`), conditional routers, tool-calling agents, and short-term thread memory (`MemorySaver`).
- **[Module 2: State & Memory](./module-2/README.md)** - State schemas (`TypedDict`, `dataclass`, Pydantic), reducers (`operator.add`, custom reducers, `RemoveMessage`), multiple input/output schemas, message trimming/filtering, conversation summarization, external SQLite memory (`SqliteSaver`), plus an extra comparison notebook ([`state-reducers-schemas.ipynb`](./module-2/state-reducers-schemas.ipynb)).
- **[Module 3: UX & Human-in-the-Loop](./module-3/README.md)** - Streaming graph outputs, static breakpoints (`interrupt_before`), editing state with human feedback, dynamic breakpoints (`interrupt`), and time travel (browsing history, replaying, and forking checkpoints).
- **[Module 4: Building Your Assistant](./module-4/README.md)** - Multi-step orchestration patterns: parallel node execution, sub-graphs, map-reduce with `Send`, and combining them into a multi-analyst Research Assistant.
- **[Module 5: Long-Term Memory](./module-5/README.md)** - Cross-thread memory with `BaseStore` (`InMemoryStore`), structured profile and collection updates using Trustcall, procedural instructions, and building the `task_mAIstro` ToDo memory agent.
- **[Module 6: Deployment](./module-6/README.md)** - Packaging and deploying `task_mAIstro` with Docker and `uv`, interacting remotely via the LangGraph SDK (background/streaming runs, thread management, cross-thread store), handling double-texting (reject, enqueue, interrupt, rollback), and creating Assistants per task category.

## Setup

### Python version

This project uses Python 3.12 managed by [`uv`](https://docs.astral.sh/uv/getting-started/installation/) (pinned in `.python-version` and `pyproject.toml`).

Install `uv` if you don't already have it:
```
# Mac/Linux/WSL
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows PowerShell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Clone repo
```
git clone https://github.com/langchain-ai/langchain-academy.git
$ cd langchain-academy
```
Or, if you prefer, you can download a zip file [here](https://github.com/langchain-ai/langchain-academy/archive/refs/heads/main.zip).

### Create an environment and install dependencies

`uv sync` will automatically use or download Python 3.12, create a `.venv` virtual environment, and install all dependencies from `pyproject.toml` and `uv.lock`.

```
$ uv sync
```

If you prefer to activate the virtual environment manually instead of prefixing commands with `uv run`:
#### Mac/Linux/WSL
```
$ source .venv/bin/activate
```
#### Windows Powershell
```
PS> .\.venv\Scripts\Activate.ps1
```

### Running notebooks
```
$ uv run jupyter notebook
```

### Setting up env variables
Briefly going over how to set up environment variables. 
#### Mac/Linux/WSL
```
$ export API_ENV_VAR="your-api-key-here"
```
#### Windows Powershell
```
PS> $env:API_ENV_VAR = "your-api-key-here"
```

### Set OpenAI API key
* If you don't have an OpenAI API key, you can sign up [here](https://openai.com/index/openai-api/).
*  Set `OPENAI_API_KEY` in your environment 

### Optional: use LangSmith LLM Gateway for chat models

Direct OpenAI access remains the default. If your organization uses
[LangSmith LLM Gateway](https://docs.langchain.com/langsmith/llm-gateway-direct-model-access),
you can route the course's `ChatOpenAI` calls through it instead. Run `uv sync`
above, which installs `langchain-openai>=1.4.1` and `langchain-core>=1.5.3`
from `pyproject.toml`, and configure an OpenAI provider secret and model access
in your LangSmith workspace.

Before starting Jupyter, set these variables in the terminal that launches it:

```bash
export LANGSMITH_GATEWAY="true"
export LANGSMITH_API_KEY="lsv2_..."
```

For PowerShell:

```powershell
$env:LANGSMITH_GATEWAY = "true"
$env:LANGSMITH_API_KEY = "lsv2_..."
```

Replace the placeholder with your real LangSmith API key. Optionally set
`LANGSMITH_GATEWAY_API_KEY` to a separate gateway key; otherwise chat calls use
`LANGSMITH_API_KEY`. The notebook setup cells prompt for the selected credential,
not an OpenAI key in gateway mode. You do not need to copy a LangSmith key into
`OPENAI_API_KEY`. Keep a real provider key for any separate direct-provider use.

`LANGSMITH_GATEWAY` accepts `true`, `1`, or `yes`, or a regional gateway root URL
such as `https://eu.gateway.smith.langchain.com`. The integration adds `/openai/v1`.
Unset it or use `false`, `0`, `no`, or an empty string to restore direct access.
Remove `OPENAI_API_BASE` and `OPENAI_BASE_URL` overrides first to avoid conflicting
endpoint settings. `OPENAI_API_BASE` takes precedence over the flag.
Restart the kernel and recreate model instances after changing routing. A root
`.env` is not loaded automatically by these notebooks; use the launching shell or
set the variables in a notebook cell before constructing the model.

For local Studio, configure the optional gateway entries in each module's
`studio/.env` instead of supplying an OpenAI key. Module 4 uses the root
`pyproject.toml` dependencies; the other Studio and deployment requirements include the same
integration minimum. The copy commands below are a direct-provider example and
do not populate gateway settings. Remote deployments in Module 6 need their own
runtime environment settings; exporting a local flag does not configure the server.

This setup affects chat model calls, not Tavily search, embeddings, remote API
access, or other services. Keep their credentials where required. LangSmith
tracing is independent of gateway routing: disabling tracing does not disable
Gateway, and `LANGSMITH_ENDPOINT` selects the LangSmith API, not the gateway URL.

### Sign up and Set LangSmith API
* Sign up for LangSmith [here](https://docs.langchain.com/langsmith/create-account-api-key#create-an-account-and-api-key), find out more about LangSmith and how to use it within your workflow [here](https://www.langchain.com/langsmith). 
*  Set `LANGSMITH_API_KEY`, `LANGSMITH_TRACING_V2="true"` `LANGSMITH_PROJECT="langchain-academy"`in your environment 
*  If you are on the EU instance also set `LANGSMITH_ENDPOINT`="https://eu.api.smith.langchain.com" as well.

### Set up Tavily API for web search

* Tavily Search API is a search engine optimized for LLMs and RAG, aimed at efficient, 
quick, and persistent search results. 
* You can sign up for an API key [here](https://tavily.com/). 
It's easy to sign up and offers a very generous free tier. Some lessons (in Module 4) will use Tavily. 

* Set `TAVILY_API_KEY` in your environment.

### Set up Studio

* Studio is a custom IDE for viewing and testing agents.
* Studio can be run locally and opened in your browser on Mac, Windows, and Linux.
* See documentation [here](https://docs.langchain.com/langsmith/studio#local-development-server) on the local Studio development server. 
* Graphs for LangGraph Studio are in the `module-n/studio/` folders for module 1-5.
* To start the local development server, run the following command in your terminal in the `/studio` directory in each module:

```
uv run langgraph dev
```

You should see the following output:
```
- 🚀 API: http://127.0.0.1:2024
- 🎨 Studio UI: https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:2024
- 📚 API Docs: http://127.0.0.1:2024/docs
```

Open your browser and navigate to the Studio UI: `https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:2024`.

* To use Studio, you will need to create a .env file with the relevant API keys
* Run this from the command line to create these files for module 1 to 5, as an example:
```
for i in {1..5}; do
  cp module-$i/studio/.env.example module-$i/studio/.env
  echo "OPENAI_API_KEY=\"$OPENAI_API_KEY\"" > module-$i/studio/.env
done
echo "TAVILY_API_KEY=\"$TAVILY_API_KEY\"" >> module-4/studio/.env
```
