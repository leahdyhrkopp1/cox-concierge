# Cox Concierge

A GenAI front desk copilot for Cox Country Club (a fictional club), built for the SMU Cox School of Business Generative AI for Business Applications capstone.

**Live site:** https://leahdyhrkopp1.github.io/cox-concierge/

## What it does

- **Ask:** Staff ask any club question and get a short, friendly answer drawn only from the club's own policies. If the policies don't cover it, it says so and points to the Manager on Duty.
- **Draft a reply:** Staff paste a member's email and get a warm, personal reply written in the club's service style.
- **Documents:** All 30 knowledge-base documents can be browsed on the site.
- **Pilot feedback:** "Helpful / Not right" ratings under each answer, with a copyable log.

## How it works (RAG)

1. The 30 club documents are built into `index.html` and split into searchable sections.
2. For each question, the page ranks the documents with BM25 keyword search. It searches the whole question and each part of a multi-part question.
3. The best-matching documents are sent to Google Gemini with instructions to answer only from them. A "Club info checked" link under each answer shows which documents were used.
4. If no Gemini key is set, the site runs in search-only mode and shows the closest passages.

## Deploy on GitHub Pages

1. Create a new public repository named `cox-concierge`.
2. Upload `index.html` (and this README) to the main branch.
3. Go to **Settings → Pages**, set **Source** to "Deploy from a branch," and choose **main** and **/(root)**. Save.
4. After about 1–2 minutes the site is live at `https://leahdyhrkopp1.github.io/cox-concierge/`.

## Turn on AI answers

1. Get a free key at https://aistudio.google.com/apikey.
2. Open the site, click **AI settings**, paste the key and click **Save and test**.
3. To give classmates AI answers, click **Copy share link** in AI settings and share that link. The key is saved only in each visitor's browser and is never committed to GitHub.

Never paste the API key into `index.html` or any file in this repository.
