# 📰 n8n arXiv Research Paper Monitor

![n8n](https://img.shields.io/badge/n8n-workflow-0F2742?style=flat-square&logo=n8n&logoColor=white)
![arXiv API](https://img.shields.io/badge/arXiv-API-0F2742?style=flat-square)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-output-0F2742?style=flat-square&logo=googlesheets&logoColor=white)

An automated, **low-code daily pipeline** built in n8n that finds new AI research papers so you don't have to. Every morning it pulls the newest "large language model" papers from arXiv, keeps only recent, relevant ones, and saves them to Google Sheets without duplicates. A separate **error workflow** logs every failure.

![Demo](docs/n8n_arxiv_monitor_demo.gif)

---

## Pipeline

```mermaid
flowchart LR
    A[⏰ Schedule Trigger<br/>daily 08:00 Asia/Karachi] --> B[🌐 HTTP Request<br/>arXiv API, 50 newest<br/>3 retries, 30 s timeout]
    B --> C[🧩 XML → JSON]
    C --> D[✂️ Split Out<br/>one item per paper]
    D --> E[✏️ Edit Fields<br/>clean title, authors,<br/>age_days, keyword, links]
    E --> F[🔍 Filter<br/>age ≤ 7 days AND<br/>keyword matched]
    F --> G[📊 Google Sheets<br/>append or update on arxiv_id]
    X[⚠️ Error Trigger] --> Y[Format error details] --> Z[📊 Errors sheet]
```

| Step | Node | What it does |
|---|---|---|
| 1 | Schedule Trigger | Runs every day at 8:00 AM (workflow time zone: Asia/Karachi). |
| 2 | HTTP Request | `GET https://export.arxiv.org/api/query?search_query=all:"large language model"&sortBy=submittedDate&sortOrder=descending&max_results=50`, with **retry on fail (3 tries)** and a 30-second timeout. |
| 3 | XML | Converts arXiv's Atom XML feed to JSON. |
| 4 | Split Out | Turns `feed.entry` into one item per paper. |
| 5 | Edit Fields | Builds 11 clean fields: `arxiv_id`, `title`, `authors` (handles one or many authors), `published`, `age_days`, `primary_category`, `matched_keyword`, `abs_url`, `pdf_url`, `summary` (first 500 characters) and `fetched_at`. |
| 6 | Filter | Keeps papers that are **at most 7 days old** *and* mention **agent(s)/agentic, reasoning, retrieval/RAG, benchmark(s) or hallucination(s)** in the title or abstract. |
| 7 | Google Sheets | **Append or update**, matched on `arxiv_id`, so running it twice never creates duplicates. |
| — | Error Handler workflow | Error Trigger → formats `timestamp`, `workflow`, `failed_node`, `error_message` and `execution_url` → appends them to an **Errors** sheet. |

## Results

First live run: **50 papers fetched → 32 relevant papers saved in about 1.2 seconds.**

![Workflow canvas](screenshots/00_workflow_canvas.jpg)
![Rows in Google Sheets](screenshots/06_task4_rows_in_google_sheet.jpg)
![Executions log](screenshots/08_task5_executions_log.jpg)

More screenshots of each step are in [`screenshots/`](screenshots/).

## Repository contents

```text
workflows/arxiv-research-monitor.json   # main workflow (import into n8n)
workflows/error-handler.json            # error workflow
screenshots/                            # one screenshot per step
docs/n8n_arxiv_monitor_demo.gif         # demo recording
```

## Set it up yourself

1. **Import the workflows.** In n8n, go to *Workflows → Import from file* and import `workflows/arxiv-research-monitor.json` and `workflows/error-handler.json`.
2. **Create a Google Sheet** with two tabs:
   - **Tab 1 (papers):** `arxiv_id, title, authors, published, age_days, primary_category, matched_keyword, abs_url, pdf_url, summary, fetched_at`
   - **Errors:** `timestamp, workflow, failed_node, error_message, execution_url`
3. **Connect Google.** Create a *Google Sheets OAuth2* credential in n8n, then select it in both Google Sheets nodes. No keys or passwords are stored in the workflow files.
4. **Point the nodes at your sheet.** In both Google Sheets nodes, replace `YOUR_SHEET_ID` with your spreadsheet ID and pick the matching tab.
5. **Link the error workflow.** Open the main workflow's *Settings → Error workflow* and select **arXiv Monitor - Error Handler**.
6. **Test, then activate.** Click *Execute workflow* to test it, then switch the workflow to **Active**.

> The arXiv API is free and needs no key. Please keep the request rate low; this workflow makes one request a day.

## What I learned

- Mapping a real problem to an event-driven pipeline: trigger → fetch → transform → filter → act
- Writing n8n expressions to clean messy data (one vs. many authors, XML quirks, date maths with Luxon)
- Making the workflow idempotent with "append or update" on a unique key
- Designing for failure: retries, a dedicated error workflow and execution monitoring
- Keeping secrets out of the workflow by using OAuth credentials

## Next steps

- Add an AI node that summarises each paper in 2–3 sentences.
- Email a daily digest of the new papers.

## Background

Built for the Artificial Intelligence course project-based learning (PBL) assignment at the University of Central Punjab (UCP), December 2026.

## Author

**Usman Sultan**, Python & Generative AI Developer
[LinkedIn](https://www.linkedin.com/in/usman-sultan-b16a53356/) · [Portfolio](https://usman-sultan7.github.io/) · [GitHub](https://github.com/Usman-Sultan7)
