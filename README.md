# VeriSight

**Ask a question about something on your screen. Get a claim-by-claim answer with source links and quoted evidence.**

[Open the notebook](notebooks/VeriSight.ipynb) · [Quick start](#quick-start) · [LangGraph pipeline](#langgraph-pipeline) · [Limitations](#limitations)

VeriSight is a Python and LangGraph prototype for checking factual claims in posts, articles, charts and other visible content. It captures one screen frame on request, identifies the statements relevant to your question and searches the web for evidence. When a claim remains unresolved, the agent can try a different query while keeping the findings it has already established.

## Why check claims separately?

Imagine a post saying *“The Demo Cup took place in May at Hall B.”* An official results page confirms the month but says nothing about the venue. A single yes-or-no answer would hide that gap.

| Claim | First search | Next action |
| --- | --- | --- |
| The Demo Cup took place in May. | Supported by the results page | Keep the finding and its citation |
| The Demo Cup took place in Hall B. | Venue missing | Search for a venue announcement |

The notebook includes this fictional example as an offline test. It checks that the month takes one attempt and the venue takes two.

## LangGraph pipeline

Screen capture and visual interpretation happen before the graph starts. If the target is unclear, the notebook can ask a follow-up question and reuse the extracted context.

```mermaid
flowchart TD
    A["Question + one screen frame"] --> B["Extract visual context"]
    B --> C{"Target clear?"}
    C -->|Yes| S
    C -->|No| D["Ask for clarification"]
    D -->|Reply received| S
    D -->|No reply| W["Wait for user"]

    subgraph Investigation["LangGraph investigation"]
        S([START]) --> P["process_claims"]
        P -->|Claims found| Q["generate_queries"]
        P -->|No claims| V["generate_verdict"]
        Q -->|New queries| T["search_web"]
        Q -->|No valid queries| V
        T --> E["evaluate_evidence"]
        E -->|Unresolved claims and budget left| Q
        E -->|Resolved or limit reached| V
        V --> F([END])
    end

    F --> R["Findings, quotes and source URLs"]
```

| Node | Responsibility |
| --- | --- |
| `process_claims` | Select relevant statements, split compound claims and assign each a stable ID for the investigation. |
| `generate_queries` | Plan up to three queries using pending claims, previous searches and missing information. |
| `search_web` | Retrieve up to five Tavily excerpts per query. Merge duplicate URL–excerpt pairs and preserve distinct passages from the same page. |
| `evaluate_evidence` | Assess up to two claims per model call. Check cited IDs and verify that quoted text appears in the retrieved excerpts. |
| `generate_verdict` | Format the findings and citations in Python without another model call. |

**Retry policy.** The graph allows up to three search rounds and three attempts per claim. Multiple queries about one claim in the same round count as one attempt. A failed search consumes a round. The graph stops early if it runs out of valid queries. This bounds each investigation to at most nine Tavily searches.

## Quick start

Use Python 3.10+ with Jupyter or VS Code. The commands below assume macOS or Linux.

```bash
git clone https://github.com/rishitsai-arch/VeriSight.git
cd VeriSight
python3 -m venv myvenv
source myvenv/bin/activate
python -m pip install -r requirements.txt
```

Open [notebooks/VeriSight.ipynb](notebooks/VeriSight.ipynb) and select `myvenv` as the Python kernel. The notebook contains the full pipeline. Earlier notebooks and helper scripts are optional.

### Run the offline demo

Leave the two live calls at the bottom commented out and choose **Run All**. The demo uses simulated model responses and search results. It requires no API keys or screen access.

Expected output starts with:

```text
Offline checks passed. Fictional demo only.
Overall: SUPPORTED
```

The checks cover selective retries, empty search results and the clarification path. They test the workflow, not real-world fact-checking accuracy.

### Check your screen

1. Create a local `.env` file in the repository root with keys from [Groq](https://console.groq.com/keys) and [Tavily](https://app.tavily.com/).

   ```dotenv
   GROQ_API_KEY=your_groq_key
   TAVILY_API_KEY=your_tavily_key
   ```

2. Close sensitive windows and notifications. On macOS, allow screen recording for the application running your notebook if prompted.
3. Run the following line in the first live cell. Enter your question, then switch to the target window during the four-second countdown.

   ```python
   question, context = ask_screen()
   ```

4. Inspect the extracted content. Check names, dates and numbers before running the next cell.

   ```python
   result = check_context(question, context)
   ```

5. Inspect the existing result without making additional API calls.

   ```python
   print(result["final_answer"])
   print(result["search_history"])
   print(result["rounds"], result["errors"])
   ```

Calling `check_context()` again reuses the visual context but starts a new investigation. It can consume more API credits.

## Reading the results

Each claim receives a verdict and, where available, matching evidence excerpts and links.

| Result | Meaning |
| --- | --- |
| `SUPPORTED` | Retrieved evidence supports the claim. |
| `CONTRADICTED` | Retrieved evidence directly conflicts with the claim. |
| `INSUFFICIENT_EVIDENCE` | The available excerpts do not settle the claim. |
| `MIXED` | Some claims are supported and others contradicted. |
| `INCOMPLETE` | Some claims are resolved and others remain open. |
| `NO_VERIFIABLE_CLAIMS` | The agent found no checkable statement relevant to the question. |

A request can also return `NEEDS_CLARIFICATION` before searching or `IMAGE_SEARCH_DEFERRED` for an image-only investigation.

## Technology

| Layer | Tools |
| --- | --- |
| Screen capture and encoding | MSS, Pillow |
| Vision and language model | Groq, configured with `qwen/qwen3.8-27b` |
| Structured responses | Pydantic |
| Web retrieval | Tavily |
| State, routing and retries | LangGraph |

## Privacy and API usage

- Live mode sends the **entire captured display** to Groq, including visible private content. Generated queries go to Tavily. Search excerpts are sent to Groq for evaluation.
- Keep `.env` out of Git. Clear notebook outputs before committing because they may contain personal information.
- The notebook uses a local budget of 1,000 output tokens per minute. A waiting message means the notebook is pacing requests. Groq may still return HTTP 429 if the account has other traffic or different limits. Review `OTPM` and `LIMITS` against your account before changing them.

## Limitations

- V1 checks textual claims extracted from a single frame. It cannot establish a photograph’s origin, detect image manipulation or verify spoken audio.
- Small text, ambiguous references and similar event names can lead to extraction errors. A scheduled event and a completed event require different evidence.
- A verified quote shows that the words appear in an excerpt. It does not establish source reliability, independence or whether the conclusion follows. Open the cited pages before relying on a finding.

## Roadmap

- [ ] Benchmark claim extraction, verdict accuracy and citation quality on labelled examples.
- [ ] Reduce API usage and latency by testing combined model calls and search caching.
- [ ] Add reverse image search and image provenance checks.
- [ ] Build a Chrome side panel for in-browser investigations.
