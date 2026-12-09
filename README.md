# Business Assistant Chatbot with Tools and a LangGraph Workflow

A tool-using business assistant built with **LangChain**, **Google Gemini**, and **LangGraph**. The project demonstrates how an assistant can select specialized tools for calculations, fixed-rate currency conversion, delivery-charge lookup, and live weather retrieval. A LangGraph workflow also demonstrates conditional routing for transactions above a configurable approval threshold.

> **Project context:** Ostad AI Engineering Bootcamp — Module 22, Set A.

## Features

- **Safe calculator:** Evaluates arithmetic expressions using Python's AST parser and an allowlist of mathematical operators; it does not use `eval()`.
- **Currency converter:** Converts between BDT, EUR, USD, GBP, and INR using the fixed rates supplied in the assignment.
- **Delivery-charge lookup:** Retrieves charges from a small predefined location-to-price table.
- **Weather tool:** Uses the Open-Meteo geocoding and forecast APIs to retrieve current weather information without an API key.
- **LangChain agent:** Uses Gemini to decide when to call the available tools and returns a natural-language response.
- **LangGraph workflow:** Uses four nodes (`read_request`, `decide_and_call_tool`, `approval_node`, and `draft_final_reply`) with conditional routing based on a BDT 100,000 threshold.
- **Error handling and evaluation:** Includes invalid-input tests and explanations of common tool/graph failure modes.

## Project structure

```text
Business-Assistant-Chatbot-LangGraph/
├── Module_22_Business_Assistant_Chatbot.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Technologies

- Python
- LangChain
- langchain-google-genai
- Google Gemini (`gemini-3.5-flash-lite` in the notebook)
- LangGraph
- Requests
- Open-Meteo API
- Google Colab

## Assignment currency rates

The converter uses fixed assignment rates (not live exchange rates):

| Currency | Value of 1 unit in BDT |
|---|---:|
| BDT | 1.00 |
| EUR | 135.34 |
| USD | 124.51 |
| GBP | 162.28 |
| INR | 1.35 |

For example, `350 EUR` converts to `47,369 BDT` using the assignment rate.

## Run in Google Colab

1. Upload `Module_22_Business_Assistant_Chatbot.ipynb` to Google Colab, or open it from this repository.
2. Install the dependencies by running the first installation cell (or install from `requirements.txt`).
3. In Colab, open **Secrets** and add a secret named `GOOGLE_API_KEY` containing your Google AI Studio API key. Enable notebook access for that secret.
4. Run the notebook from top to bottom using **Runtime → Run all**.
5. Review the printed tool calls, API results, graph diagram, and scenario outputs.

**Security:** Never paste an API key directly into a notebook cell or commit it to GitHub. The notebook reads the key from Google Colab Secrets.

## Example tests included

### Part A — Tools and agent

- `What is 48 * 275 + 1200?` → calculator
- `Convert 350 EUR to BDT.` → currency converter
- Delivery charge for inside Dhaka → delivery-charge tool
- Delivery charge for outside Dhaka → delivery-charge tool
- General greeting → no tool required

### Part B — External API

- Weather lookup for Dhaka
- Weather lookup for London
- Invalid city input to demonstrate a friendly error response
- Agent-level weather request to verify that the agent selects `weather_tool`

Weather readings are live and will change over time.

### Part C — LangGraph

- 50,000 BDT: follows the direct path to the final reply without approval.
- 150,000 BDT: routes through the approval node before the final reply.

The graph path is printed for both scenarios.

## Approval workflow limitation

The notebook demonstrates approval-state logic and conditional routing. The large-transaction example supplies `human_confirmation = "yes"` in the initial state, so this is a **simulated approval**, not a live pause-and-resume human approval interface. The notebook does not connect to a payment gateway and does not execute financial transactions.

## Notes and limitations

- Currency conversion uses fixed assignment rates and is not intended for real financial transactions.
- Delivery charges are illustrative values stored in a local Python dictionary.
- Weather results depend on the external Open-Meteo service and network availability.
- Gemini usage requires a valid API key and may be subject to model availability, quotas, and billing terms.
- The notebook was designed for Google Colab; local execution requires adapting the Colab Secrets key retrieval cell.

## License

This repository is shared under the MIT License. See [LICENSE](LICENSE).

## Author

**Rabea Basry**  
Information & Communication Engineering student  
Project completed as part of the Ostad AI Engineering Bootcamp, Module 22.
