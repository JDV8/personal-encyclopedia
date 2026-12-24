# Web-scale datasets and data curation

**Prerequisites:** [Next-token prediction as compression](01-next-token-prediction-as-compression.md), [Tokenization](../01-tokenization/README.md)

The raw internet is messy, repetitive, and full of spam, SEO slop, boilerplate navigation menus, and machine-generated junk. One of the biggest lessons of modern LLM research is **garbage in, garbage out**: curating a clean, diverse dataset matters just as much as architecture or GPU count.

```mermaid
flowchart LR
    CC["Raw Common Crawl<br/>(Petabytes of HTML)"] --> URL["1. URL & Domain Filtering<br/>(drop malware, spam, adult)"]
    URL --> EXT["2. Text Extraction<br/>(strip HTML, nav, ads)"]
    EXT --> LANG["3. Language & Quality<br/>(FastText / classifier filters)"]
    LANG --> DEDUP["4. Deduplication<br/>(exact + MinHash fuzzy)"]
    DEDUP --> PII["5. PII Scrubbing & Mixing<br/>(web + code + books + math)"]
    PII --> OUT["Clean Pretraining Corpus<br/>(e.g., FineWeb: 15T tokens)"]
```

## Inside a modern pretraining pipeline (FineWeb)

In the opening minutes of [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=60s), Andrej Karpathy walks through Hugging Face's open **FineWeb** dataset (~15 trillion tokens, ~44 TB of clean text) as a concrete blueprint for how frontier labs build pretraining data from **Common Crawl** (a non-profit archive crawling billions of web pages since 2007):

1. **URL filtering:** blocklist known spam farms, malware domains, and low-value boilerplate sites before downloading text.
2. **Text extraction:** strip HTML tags, CSS, JavaScript, cookie banners, and sidebars using tools like `trafilatura` so only readable prose remains.
3. **Language identification:** run fast classifiers (like FastText) to route languages into controlled mixtures.
4. **Heuristic & model-based quality filtering:** drop pages with broken punctuation, excessive boilerplate, or gibberish. A breakthrough in 2024 was **FineWeb-Edu** (used in Karpathy's GPT-2 reproduction), which used an existing LLM to score web pages from 0–5 on educational value and kept only high-scoring pages — yielding huge gains on reasoning benchmarks with far fewer tokens!
5. **Deduplication:** web scrapes contain thousands of copies of identical boilerplate disclaimers, syndicated articles, and license headers. Removing exact and near-duplicates (via **MinHash LSH**) prevents the model from wasting capacity memorizing repeated text and reduces verbatim regurgitations.
6. **PII removal and domain mixing:** strip emails, SSNs, and phone numbers, then blend web prose with **source code** (GitHub — which dramatically boosts general reasoning even on non-coding tasks!), scientific papers (arXiv), encyclopedias (Wikipedia), and synthetic educational textbooks.

## Token budgets and the "data wall"

Early LLMs trained on modest corpora: GPT-2 (2019) saw ~10 billion tokens (WebText); GPT-3 (2020) saw ~300 billion tokens. By 2024–2025, Llama 3 trained on **15 trillion tokens**, and frontier models consume 15–30+ trillion tokens. Because high-quality human-written public web text is finite (estimated on the order of tens of trillions of unique tokens), labs increasingly rely on careful upsampling of high-signal domains (code, math, science) and high-quality **synthetic data** to sustain progress.

## Key ideas

- Raw web crawls like Common Crawl require aggressive multi-stage filtering (URL, HTML extraction, language, quality classifiers, deduplication, and PII scrubbing).
- Deduplication and educational quality filtering (like FineWeb-Edu) dramatically improve model capability per training FLOP.
- Mixing in source code, mathematics, and technical literature improves reasoning broadly across all domains.

## Where this leads

- Next: [Scaling laws: Kaplan and Chinchilla](03-scaling-laws-kaplan-and-chinchilla.md)
- Related: [Benchmarks, evaluation, and contamination](../06-capabilities-limits-and-interpretability/06-benchmarks-evaluation-and-contamination.md)
