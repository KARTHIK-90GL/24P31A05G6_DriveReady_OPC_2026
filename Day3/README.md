# Coffee Corner AI Assistant — Task 3

A Google Colab notebook demonstrating how to build and test a conversational coffee-shop assistant with LangChain and Groq. The notebook explores prompt templates, conversation history, CSV-based response checks, a LangChain agent, and model configuration through Groq's OpenAI-compatible API.

## Project file

- `Task3.ipynb` — notebook containing setup, chatbot implementation, test examples, agent usage, and model-configuration experiments.
- `tests.csv` — an external test-data file expected by the notebook's CSV test functions. It is not embedded in the notebook and must be supplied separately.

## Features

- **Groq model setup:** initializes `openai/gpt-oss-20b` through `ChatGroq`.
- **Prompt templates:** uses `ChatPromptTemplate` and `MessagesPlaceholder` to combine system instructions, conversation history, and the latest question.
- **Conversation memory:** stores user and assistant turns in a Python list for subsequent calls.
- **Coffee-shop assistant:** answers questions using the Coffee Corner menu and business rules.
- **CSV-based checks:** reads test questions and required phrases from a CSV file and reports PASS/FAIL results.
- **LangChain agent example:** creates an agent with the configured model and an empty tool list.
- **Model configuration experiment:** uses `ChatOpenAI` with Groq's OpenAI-compatible API endpoint and changes the temperature setting.
- **Task classification example:** labels sample jobs as plain code, one LLM call, or an agent.

## Coffee Corner menu

| Item | Price |
|---|---:|
| Espresso | ₹120 |
| Cappuccino | ₹150 |
| Latte | ₹170 |
| Cold coffee | ₹180 |

The system prompt also states that bulk orders require 24 hours' notice. The assistant is instructed not to invent menu items or prices, not to promise a delivery time or place, and to say it will check with the owner when information is unavailable. Replies should be friendly, under 50 words, and in English or Telugu to match the customer.

## Technology stack

- Python
- Google Colab
- LangChain
- LangChain Groq integration (`langchain-groq`)
- LangChain OpenAI-compatible integration (`langchain-openai`)
- Groq API

## Requirements

- Python 3.9 or later, or Google Colab
- A valid Groq API key
- Packages:
  - `langchain`
  - `langchain-groq`
  - `langchain-openai`

The notebook installs some packages in its cells. For a local environment, install the dependencies with:

```bash
pip install langchain langchain-groq langchain-openai
```

## Setup and execution

### Google Colab

1. Open `Task3.ipynb` in Google Colab.
2. Open the **Secrets** panel in the left sidebar.
3. Add a secret named `GROQ_API_KEY` containing your Groq API key.
4. Allow the notebook to access the secret.
5. Upload `tests.csv` to the notebook working directory if you want to run the CSV tests.
6. Run the cells in order.

The setup code reads the key using `google.colab.userdata`, which is specific to Google Colab.

### Local Python environment

Set the API key as an environment variable:

```bash
# macOS / Linux
export GROQ_API_KEY="your-groq-api-key"

# Windows PowerShell
$env:GROQ_API_KEY="your-groq-api-key"
```

When running outside Colab, replace the `google.colab.userdata` lookup with environment-variable access. Never commit your API key to source control.

## Using the assistant

The notebook defines an `ask(question)` function. It sends the current question, stored conversation history, and system prompt through the LangChain chain:

```python
print(ask("What is the price of espresso?"))
print(ask("Do you have cold coffee?"))
```

The conversation history is updated with each question and answer, allowing later questions to use earlier chat context.

## CSV test file format

The `run_tests()` function reads a CSV file with two required column names:

```csv
question,must_include
What is the price of espresso?,120
Do you sell cold coffee?,cold coffee
```

Each test sends its question to the chain with an empty history and checks whether the `must_include` text appears in the generated answer, without case sensitivity.

The notebook contains calls using both `/content/tests.csv` and `tests.csv`. Make sure the path passed to `run_tests()` matches the location where you uploaded the CSV file.

The test is a simple substring check; it does not assess whether the full answer is correct, safe, or well-written. Model outputs can vary, so a test may fail even when the answer is broadly acceptable.

## LangChain agent example

The notebook creates an agent using `create_agent()` and passes an empty tools list. This demonstrates the agent interface, but the example does not connect an external menu, inventory, ordering, or availability tool.

## Model configuration experiment

The notebook later switches to `ChatOpenAI` configured with:

- Model: `openai/gpt-oss-20b`
- Base URL: `https://api.groq.com/openai/v1`
- API key: the Groq API key stored in Colab Secrets
- Temperature: `1.0`

This uses Groq's OpenAI-compatible endpoint; it does not require an OpenAI API key. The notebook runs the CSV tests more than once to compare generated results under the changed configuration.

## Important notes and limitations

- The notebook begins with a **Sweet Crumbs Home Bakery** prompt, then later replaces it with the **Coffee Corner** prompt. Run the cells in order and use the later Coffee Corner configuration for the coffee-shop examples.
- The CSV test file is referenced by the notebook but is not included inside `Task3.ipynb`. Provide your own `tests.csv` with the required columns.
- The notebook uses in-memory conversation history; it is not persistent across fresh runtime sessions.
- The test function checks required text only; it is not a complete evaluation framework.
- The agent example has no tools configured, so it cannot perform live availability checks or place orders.
- Menu details are hard-coded in the system prompt rather than retrieved from a live database.
- The assistant provides information only; it does not process real purchases.
- Review generated responses and verify business information before using the assistant with customers.

## Possible improvements

- Include and version-control a representative `tests.csv` file that contains no secrets or private customer data.
- Add tests for totals, unavailable items, order notice, and unsupported delivery questions.
- Use deterministic checks for price calculations instead of relying only on generated text.
- Add validated tools for menu lookup and order handling if those workflows are needed.
- Persist conversation history securely if continuity across sessions is required.
- Compare model settings with a repeatable evaluation set and document the results.

