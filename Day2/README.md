# Sweet Crumbs Home Bakery Chatbot — Task 2

A Google Colab/Python notebook that builds an interactive customer-support chatbot for **Sweet Crumbs Home Bakery** using Groq-hosted language models. Compared with the basic assistant in Task 1, this notebook adds a menu with prices, a price-calculation tool, conversation history, logging, and basic API error handling.

## Project file

- `Task2.ipynb` — notebook containing setup, model initialization, bakery instructions, a basic assistant example, a Prompt Guard demonstration, and an interactive chatbot.

## Features

- **Bakery information:** shares the bakery name, menu, prices, and ordering requirements.
- **Menu and prices:** plum cake (₹500), chocolate cake (₹650), and cupcake (₹80).
- **Order guidance:** states that orders require 24 hours' notice and that eggless versions are available for all cakes.
- **Price calculation:** `get_price(item, qty=1)` calculates the total for a menu item.
- **Call logging:** the `@log_call` decorator prints the function call and its result.
- **Conversation history:** stores system, user, and assistant messages and sends recent messages to the model.
- **Interactive chat:** accepts messages until the user enters `bye`, `exit`, or `quit`.
- **Basic error handling:** provides a retry message for rate-limit and connection errors.
- **Prompt Guard example:** demonstrates a separate call to `meta-llama/llama-prompt-guard-2-22m`.

## Technology stack

- Python
- Google Colab
- Groq API and Groq Python SDK (`groq`)
- LangChain Groq integration (`langchain_groq`)
- Groq-hosted models:
  - `openai/gpt-oss-120b` for the initial assistant example
  - `openai/gpt-oss-20b` for the interactive chatbot
  - `meta-llama/llama-prompt-guard-2-22m` for the standalone Prompt Guard demonstration

## Requirements

- Python 3.9 or later (or Google Colab)
- A valid Groq API key
- Python packages used by the notebook:
  - `langchain_groq`
  - `groq`
  - `openai` (for the exception imports in the notebook)

The notebook installs `langchain_groq` in its first cell. If setting up a local environment, install the packages with:

```bash
pip install langchain-groq groq openai
```

## Setup and execution

### Google Colab

1. Open `Task2.ipynb` in Google Colab.
2. Open the **Secrets** panel in the left sidebar.
3. Add a secret named `GROQ_API_KEY` and store your Groq API key in it.
4. Allow the notebook to access that secret.
5. Run the cells from top to bottom.
6. When the interactive chatbot starts, enter a message at the `You:` prompt.
7. Enter `bye`, `exit`, or `quit` to end the chat.

The notebook uses `google.colab.userdata` to retrieve the API key, so this setup code is Colab-specific.

### Local Python environment

Set the API key as an environment variable before running equivalent code:

```bash
# macOS / Linux
export GROQ_API_KEY="your-groq-api-key"

# Windows PowerShell
$env:GROQ_API_KEY="your-groq-api-key"
```

When running outside Colab, replace the `google.colab.userdata` lookup with environment-variable access. Keep the key out of source files and version control.

## Menu and price examples

| Item | Price |
|---|---:|
| Plum cake | ₹500 |
| Chocolate cake | ₹650 |
| Cupcake | ₹80 |

Example price calculation from the notebook:

```python
get_price("cupcake", 6)
```

Expected total: `₹480`.

The function uses the `MENU` dictionary and multiplies the listed item price by the requested quantity.

## How the chatbot works

1. The notebook initializes a Groq client and selects the chat model.
2. A system prompt provides the bakery's menu, prices, order-notice requirement, eggless options, response rules, and language preference.
3. The `chat()` function adds the customer's message to `history`.
4. Recent conversation messages are sent to the Groq chat-completions API.
5. The assistant response is added to the conversation history and displayed.
6. The loop continues until the customer enters an exit word.

The assistant is instructed to keep replies under 50 words, respond in English or Telugu to match the customer, avoid promising delivery times, and say it will check with the owner when information is not in the supplied facts.

## Prompt Guard demonstration

The notebook includes a separate example request to `meta-llama/llama-prompt-guard-2-22m`. It sends an example instruction-override/unsafe-request message and prints the model's returned score.

**Important:** This demonstration is not integrated into the `chat()` message flow. The interactive chatbot does not currently use the Prompt Guard result to approve, reject, or filter customer messages.

## Notes and limitations

- The menu and prices are hard-coded in the notebook; they are not loaded from a live inventory or ordering system.
- `get_price()` expects an item name present in `MENU`. Unknown items can raise a `KeyError`.
- The notebook stores conversation history in memory for the current Python session. It does not provide persistent customer records.
- The `MAX_TURNS` setting is applied as a slice of recent history messages; it is not a database-backed conversation store.
- The chatbot provides information and calculates sample totals; it does not submit or confirm real bakery orders.
- Delivery timing is intentionally not promised by the assistant.
- Review model responses and verify prices and business details before using the chatbot with customers.
- Model identifiers and API behavior can change. Consult Groq's current documentation if a model is unavailable.

## Possible improvements

- Validate menu item names and quantities before calculating prices.
- Connect the chatbot to a secure order-management system.
- Persist conversation state appropriately if returning customers need continuity.
- Integrate Prompt Guard into the message-handling flow and test the full safety workflow.
- Add tests for menu prices, quantity calculations, conversation behavior, and error handling.
- Move menu and business information into a configuration file or database so updates do not require editing the chatbot code.

