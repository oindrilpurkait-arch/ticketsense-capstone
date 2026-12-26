# TicketSense

TicketSense classifies customer-support tickets and resolves routine order requests for Kartly, a mock online retailer. It was built for Mini Capstone 1 of the IIT Delhi FDE October 2026 cohort.

[Open the completed notebook](./TicketSense_Assignment.ipynb) for the implementation, evaluation outputs, and API tests.

## How it works

The classifier maps messages to 12 Kartly intents plus `OTHER` and validates its structured output with Pydantic. The resolution agent handles `track_order`, `cancel_order`, `get_refund`, and `track_refund` using Python tools backed by mock order records. A verifier checks order IDs, tracking IDs, dates, amounts, and policy constraints against tool observations before releasing a reply. Tickets that need a human receive a handoff.

```mermaid
flowchart LR
    T[Customer ticket] --> C[Intent classifier]
    C -->|Confident and routable| A[Resolution agent]
    C -->|Uncertain or outside agent scope| H[Human handoff]
    A <-->|Tool calls and observations| O[Mock order database]
    A --> V[Reply verifier]
    V -->|Pass| R[Customer reply]
    V -->|Check failed| H
```

## Final results

Three prompt versions were compared on **30 DEV tickets**, with few-shot examples drawn from a separate **30-ticket POOL**. The winning `v1-zero` prompt was used for the held-out comparison of both models on **60 TEST tickets**. Agent actions were evaluated separately on **32 tickets**. [Bitext customer-support dataset](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset)

| Metric | Final result |
| --- | --- |
| TEST intent accuracy with `openai/gpt-oss-120b` | **88.3% (53/60)** |
| Agent action accuracy after verification | **90.6% (29/32)** |
| Customer replies containing unverified facts | **0** |
| Policy violations | **0** |
| Estimated classification cost per 1,000 tickets | **$0.076** for 20B and **$0.196** for 120B |
| API tests | **5/5 passed** |

## Run in Google Colab

1. Download [`TicketSense_Assignment.ipynb`](./TicketSense_Assignment.ipynb) and open it in [Google Colab](https://colab.research.google.com/) using **File → Upload notebook**.
2. In Colab's **Secrets** panel, add your Groq key as `GROQ_API_KEY` and enable notebook access.
3. Use a CPU runtime and run the notebook in order. To preserve model replies across sessions, set `SAVE_CACHE_TO_DRIVE = True` in cell **0.4** before running Part 0.

## API

The notebook exercises the FastAPI app in-process with `TestClient`.

| Endpoint | Behavior |
| --- | --- |
| `GET /healthz` | Returns the app's health status. |
| `POST /tickets` | Accepts a ticket ID and message, then returns the intent, action, reply, and human-handoff flag. The response body and `X-Request-ID` header carry the same request ID. |

Invalid input returns **HTTP 422**. A model failure returns **HTTP 200** with `needs_human: true`. Batch classification limits concurrency, retries transient model failures, and emits structured logs without customer message text.
