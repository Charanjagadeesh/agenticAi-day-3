# Agentic AI – Day 3

A beginner-friendly **LLM-powered bakery assistant** built with **LangChain** and **Groq**. This notebook demonstrates how to connect a chat model, define clear assistant instructions, maintain conversation history, and test responses using CSV test cases.

## Project Overview

The assistant represents **Sweet Crumbs Home Bakery**. It answers customer questions using the bakery information provided in its system prompt and follows simple response rules.

### Bakery information used

| Item / Policy | Details |
|---|---|
| Plum cake | Rs 500 |
| Chocolate cake | Rs 650 |
| Cupcake | Rs 80 each |
| Order notice | 24 hours |
| Eggless options | Available for all cakes |

The assistant is instructed not to invent delivery locations or times. When information is not provided, it should say: **"I'll check with the owner."** It is also prompted to reply in English or Telugu to match the customer and keep answers under 50 words.

## Concepts Covered

- **Groq + LangChain:** Connect to the Groq chat model through `ChatGroq`.
- **Prompt templates:** Use `ChatPromptTemplate` to define system and user messages.
- **Conversation memory:** Use `MessagesPlaceholder` and a `history` list to retain earlier messages in the current session.
- **LCEL chain:** Connect the prompt, language model, and `StrOutputParser` using the pipe operator.
- **Reusable function:** Use `ask()` to send a question and update conversation history.
- **CSV testing:** Create test cases and check whether the assistant response contains the expected text.

## Repository Contents

| File | Description |
|---|---|
| `Untitled3.ipynb` | Day 3 notebook with the chatbot implementation and CSV-based tests |
| `README.md` | Project overview, concepts, and setup instructions |

## Requirements

- Python 3
- A Groq API key
- The following Python packages:
  - `langchain`
  - `langchain-groq`

## Run the Notebook

1. Open [Untitled3.ipynb](./Untitled3.ipynb) in GitHub.
2. Select **Open in Colab** if available, or open Google Colab and upload the notebook.
3. In Google Colab, open **Secrets** (key icon) and add a secret named `GROQ_API_KEY`.
4. Paste your Groq API key as the secret value and enable notebook access to it.
5. Run the notebook cells from top to bottom.

The notebook installs the packages with:

```bash
pip install -q langchain langchain-groq
```

It reads the API key from Colab Secrets:

```python
from google.colab import userdata
import os

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

**Security:** Never paste your API key directly into the notebook or commit it to GitHub. Keep it in Colab Secrets or another secure environment variable.

## Testing

The notebook creates a `test.csv` file with four example questions, then runs `run_tests()` to compare each model response with an expected keyword.

The saved notebook output reports **4/4 tests passed (100%)**. Results may vary when the model is run again because responses are generated dynamically.

## Example Questions

- Do you have eggless chocolate cake?
- How much is a plum cake?
- Can you deliver to Hyderabad at 5 PM?
- cupcake price entha?

## Notes

- Conversation history is stored in a Python list for the current notebook session; it is not permanent storage.
- The bakery details are example data defined in the system prompt. Update those facts and test cases when adapting the assistant for another business.

---

**Learning goal:** Practice building a simple conversational AI application with LangChain, Groq, prompt engineering, chat history, and basic response testing.
