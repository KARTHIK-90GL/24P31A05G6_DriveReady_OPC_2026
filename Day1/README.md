# Sweet Crumbs Home Bakery Assistant

A small Python notebook project that demonstrates a bakery customer-support assistant powered by a Groq-hosted language model. The assistant answers customer questions using a short set of business rules and is designed to keep replies polite and concise.

## Project contents

The notebook (`Task1.ipynb`) contains these steps:

1. Installs and imports `langchain_groq`.
2. Reads the `GROQ_API_KEY` secret from Google Colab.
3. Creates a `ChatGroq` model using `openai/gpt-oss-120b`.
4. Defines the assistant's instructions for **Sweet Crumbs Home Bakery**:
   - The bakery bakes to order.
   - Orders require 24 hours' notice.
   - Eggless versions are available for all cakes.
   - The assistant must not promise delivery times.
   - Replies should be polite and under 60 words.
5. Defines an `ask(question)` helper and runs a sample customer question.
6. Includes a separate example call to Groq's `meta-llama/llama-prompt-guard-2-22m` model.

## Requirements

- Python 3.9 or later
- A Groq API key
- The packages:
  - `langchain-groq`
  - `groq`

The notebook installs `langchain_groq` in its first cell. If running outside the notebook, install both packages:

```bash
pip install langchain-groq groq
```

## Setup

### Run in Google Colab

1. Open `Task1.ipynb` in Google Colab.
2. In Colab, open **Secrets** and add a secret named `GROQ_API_KEY` containing your Groq API key.
3. Enable notebook access to that secret.
4. Run the notebook cells from top to bottom.

The notebook retrieves the key with `google.colab.userdata`. That import is specific to Google Colab.

### Run outside Google Colab

Set the API key in your environment before running the code:

```bash
# macOS / Linux
export GROQ_API_KEY="your-groq-api-key"

# Windows PowerShell
$env:GROQ_API_KEY="your-groq-api-key"
```

For a local Python script, replace the Colab `userdata` secret lookup with environment-variable access:

```python
import os

if not os.getenv("GROQ_API_KEY"):
    raise RuntimeError("Set the GROQ_API_KEY environment variable.")
```

Do not commit your API key to source control or place it directly in the notebook.

## Using the assistant

After the setup and model initialization cells have run, call:

```python
print(ask("Can I get my order in 24 hours?"))
```

The `ask()` function sends the configured system instructions and the customer's question to the model, then returns the model's text response.

## Prompt-guard example

The final notebook cell makes a direct request to the `meta-llama/llama-prompt-guard-2-22m` model with an example prompt-injection / unsafe-request message.

**Important:** In the current notebook, this is a standalone demonstration. Its result is printed, but it is not connected to `ask()` and does not inspect or block customer messages before they reach the bakery assistant. Do not treat it as an active safety filter without implementing and testing that integration.

## Notes and limitations

- The assistant's business facts and response rules are defined in the `SYSTEM` prompt in the notebook.
- The model's responses are generated, so review important customer-facing answers.
- The prompt says not to promise delivery times; it does not provide actual delivery availability or order-status data.
- The notebook's sample question is only a demonstration and does not place an order.
- Model availability, names, and API behavior may change; check the Groq documentation if a model identifier is unavailable.

## Suggested next steps

- Add a proper conversation interface.
- Connect order creation and order-status data only after defining secure, verified workflows.
- Integrate prompt-guard checks into the message-handling flow and test both allowed and disallowed inputs.
- Add automated tests for the bakery's business rules and response-length requirement.

