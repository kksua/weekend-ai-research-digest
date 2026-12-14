<p align="center">
  <img
    src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=36&pause=1500&color=F1B4DF&center=true&vCenter=true&width=950&lines=Weekend+AI+Research+Digest"
    alt="Weekend AI Research Digest"
  />
</p>


<p align="center">
  Personalised AI research monitoring with sourced summaries, persistent deduplication and scheduled email delivery.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-D1ECFC?style=for-the-badge&logo=n8n&logoColor=262626" alt="n8n" />
  <img src="https://img.shields.io/badge/JavaScript-D1ECFC?style=for-the-badge&logo=javascript&logoColor=262626" alt="JavaScript" />
  <img src="https://img.shields.io/badge/OpenAI%20API-C298C9?style=for-the-badge&logoColor=262626" alt="OpenAI API" />
  <img src="https://img.shields.io/badge/Gmail-F1B4DF?style=for-the-badge&logo=gmail&logoColor=262626" alt="Gmail" />
</p>

---

### Workflow Preview

<img width="1001" height="577" alt="Screenshot 2026-12-14 at 13 38 35" src="https://github.com/user-attachments/assets/87b67740-e09b-45d0-b208-e610444c6d45" />


> The workflow gathers recent AI papers, selects relevant articles, summarises their abstracts and delivers a weekend digest while keeping delivery history and execution logs.

---

## About the Project

Keeping up with AI research often means checking several websites, revisiting the same papers and deciding which findings are relevant to practical projects.

I built this n8n workflow to automate that process around my interests in agents, RAG, evaluation, security, efficiency and workplace automation. It combines paper discovery, configurable ranking, abstract-based AI summaries and email delivery.

The schedule is configured for **07:00 every Saturday and Sunday**, using **Europe/Paris** time. Each digest includes up to **five previously unsent papers**, split between new research and recent work gaining attention.

I also added persistent delivery tracking and run logs so the workflow can be inspected when a source, summary or email step fails.

---

## Key Assumptions

I used my own research-reading routine as the starting point:

- **Which papers match the topics I actually follow?**
- **Is this a new paper, or an older paper gaining attention?**
- **Have I already received it through another source?**
- **What do the authors claim, and what evidence appears in the abstract?**
- **Could the idea be useful in an enterprise workflow?**
- **What happened if a source or delivery step failed?**

These questions guided the ranking rules, email structure and delivery records.

**Attention is not readership.** Hugging Face upvotes indicate engagement on that platform, while citation counts indicate scholarly attention. Neither proves scientific quality, and missing metrics are treated as unknown.

---

## Research Sources and Stored Data

This project uses live API responses rather than a fixed downloaded dataset. The number of available papers changes between runs.

| Source or table | Contents and purpose |
| --- | --- |
| Hugging Face Papers | Trending research entries, including arXiv identifiers, metadata, abstracts and available upvotes |
| Semantic Scholar | Recent computer-science papers matching the configured AI query, with publication metadata and citation counts |
| `sent_ai_articles` | Paper identifiers, delivery timestamps, Gmail message IDs, topic labels and ranking information |
| `ai_digest_run_log` | Run status, source availability, selection counts, delivery status, duration and available model-usage information |

The workflow discovers arXiv papers through **Hugging Face Papers**; it does not currently query the arXiv API directly. Google Scholar is not part of this implementation.

**Sources:** [Hugging Face Papers](https://huggingface.co/papers) · [Semantic Scholar API](https://www.semanticscholar.org/product/api)

---

## Main Features

- Weekend scheduling with a configurable timezone
- Topic-based filtering and explainable ranking
- Separate sections for new research and recent papers gaining attention
- Persistent deduplication across sources and previous deliveries
- Abstract-based AI summaries with source links
- Clearly labelled abstract excerpts when summary generation fails
- HTML email delivery through Gmail
- Bounded retries for temporary research-source errors
- Coverage warnings when only part of the research sources is available
- Delivery records and execution logs for troubleshooting

---

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/Orchestration-C298C9?style=for-the-badge&logoColor=262626" alt="Orchestration" />
  &nbsp;&nbsp;&nbsp;:&nbsp;&nbsp;&nbsp; n8n · Schedule Trigger · HTTP Request · Data Tables
</p>

<p>
  <img src="https://img.shields.io/badge/Processing-F1B4DF?style=for-the-badge&logoColor=262626" alt="Processing" />
  &nbsp;&nbsp;&nbsp;:&nbsp;&nbsp;&nbsp; JavaScript · Filtering · Identifier Normalisation · Ranking
</p>

<p>
  <img src="https://img.shields.io/badge/AI%20Summaries-D1ECFC?style=for-the-badge&logoColor=262626" alt="AI Summaries" />
  &nbsp;&nbsp;&nbsp;:&nbsp;&nbsp;&nbsp; OpenAI API · Structured Output · Abstract-Based Summarisation
</p>

<p>
  <img src="https://img.shields.io/badge/Delivery-C298C9?style=for-the-badge&logoColor=262626" alt="Delivery" />
  &nbsp;&nbsp;&nbsp;:&nbsp;&nbsp;&nbsp; Gmail OAuth2 · HTML Email · Persistent Delivery History
</p>

---

## Data Preparation and Workflow Design

### Data preparation

- Normalise arXiv identifiers by removing revision suffixes such as `v1` and `v2`
- Normalise DOI values and preserve Semantic Scholar identifiers
- Merge duplicate entries using available identifiers
- Use exact normalised titles as a fallback, with a minimum title length and safeguards for conflicting identifiers
- Compare candidates against delivery history and unresolved delivery records
- Filter by publication window and configured topic relevance

### Workflow structure

```mermaid
flowchart TD
    A["Weekend schedule"] --> B["Open run log and check overlap"]
    B --> C["Load history and fetch research"]
    C --> D["Normalise, deduplicate and rank"]
    D --> E{"Outcome"}
    E -->|Papers selected| F["Summarise abstracts and build email"]
    F --> G["Send Gmail digest"]
    G -->|Confirmed success| H["Save paper delivery records"]
    G -->|Send error| I["Classify delivery failure or uncertainty"]
    E -->|Nothing new or sources failed| J["Record outcome"]
    H --> J
    I --> J
    J --> K["Write final log and alert if needed"]
```

The graph shows the main processing stages. Retry branches, summary validation and individual Data Table operations are grouped for readability.

---

## Workflow Analysis

### Research Discovery

Fetches recent papers from Hugging Face Papers and relevant research from Semantic Scholar within a 90-day window. Temporary failures trigger bounded retries. Partial coverage is flagged in the email; complete source failure is logged and triggers an alert attempt.

### Personalised Selection

Filters papers by topic and ranks them using:

| Component | Weight |
| --- | --- |
| Topic relevance | 50% |
| Freshness | 20% |
| Available attention signals | 30% |

Title matches receive extra weight. Upvotes and citations are normalised separately, with citations ignored for papers under 14 days old. Missing attention signals are excluded from scoring.

New papers are prioritised, with topic limits encouraging variety.

### AI Summaries

Generates abstract-based summaries covering contributions, reported evidence, possible enterprise applications and stated limitations. Prompts treat source text as untrusted, and validation checks output structure rather than factual accuracy.

If summarisation fails, the email includes a labelled abstract excerpt.

### Delivery and Logging

Records each paper after Gmail confirms sending, preserving its message ID. Uncertain deliveries require review before resending. An overlap guard reduces concurrent runs but does not guarantee exactly-once delivery.

Run logs capture source availability, selection counts, summary failures, delivery status, duration and available token usage. Cost estimates require configured pricing.

---

## Setup

1. Import the sanitised workflow JSON into an n8n instance that supports the nodes used in the export.
2. Create `sent_ai_articles` and `ai_digest_run_log` Data Tables with the fields referenced by the workflow. Match the column names and data types shown in the node mappings and Code-node outputs.
3. Reconnect every Data Table node to your own tables. Exported table IDs are instance-specific.
4. Connect your own **OpenAI API** and **Gmail OAuth2** credentials.
5. Set the recipient in both **Email Digest** and **Send Operational Alert**.
6. Review **Digest Settings** for topics, ranking weights, publication windows, model availability and token limits. The selected model must be available to your API account.
7. Verify that held-delivery filtering includes `delivery_uncertain`, `sending`, `reviewed_sent` and `delivered_history_failed`, with the intended OR matching behaviour.
8. Confirm the timezone is **Europe/Paris** and review the schedule before publishing.
9. Run a controlled manual execution, inspect the received email, and check its delivery-history and run-log records before enabling scheduled runs.

Model API usage and n8n hosting may incur charges. This repository does not include credentials or access to the original workspace.



It gave me practical experience connecting APIs, designing persistent state, debugging branching logic and distinguishing confirmed delivery from uncertain outcomes. The next step is to measure selection relevance and summary grounding using an annotated evaluation set.
