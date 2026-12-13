# AAAFIX by ENDURE — High-Performance Brand Name & Domain Name Combinatorial Generator

> A Local-First, Client-Side Brand Name & Domain Mining Engine — Unlimited Combination Blocks, Per-Segment Length/Regex/Vowel Filters, Non-Blocking Web Worker Processing (Up to 50M Combinations), IndexedDB Persistence, Infinite-Scroll Inspection, and One-Click TXT/CSV Workflows.

📦 **Repo on Github:** [github.com/iendure/aaafix](https://github.com/iendure/aaafix/) · **ENDURE Apps:**  [apps.endure.digital](https://apps.endure.digital/)

&nbsp;

<a href="https://endure.digital" title="ENDURE AAAFIX — Brand Name & Domain Name Combinatorial Generator"><img src="https://raw.githubusercontent.com/iendure/aaafix/refs/heads/main/og-image.jpg" alt="ENDURE AAAFIX — Brand Name & Domain Name Combinatorial Generator" width="100%" /></a>

**Turn unstructured naming brainstorms into clean, scalable domain candidate lists. ⚡ Multi-block Cartesian synthesis, Web Worker execution, IndexedDB storage, regex and phonetic filters, custom TLD cross-multiplication, and zero-server privacy. 🛠️ Single-file HTML5 app built by ENDURE.**

`#domain-names` `#domain-investing` `#domaining` `#brand-naming` `#domain-generator` `#naming-tool` `#html5` `#javascript` `#web-workers` `#indexeddb` `#endure` `#aaafix`

[![Author](https://img.shields.io/badge/Author-ENDURE%20(%40iendure)-00e0af?style=for-the-badge)](https://github.com/iendure) [![Website](https://img.shields.io/badge/Garden-endure.digital-111317?style=for-the-badge)](https://endure.digital) [![Lab](https://img.shields.io/badge/Lab-endure.digital%2Fen%2Flab-161b22?style=for-the-badge)](https://endure.digital/en/lab/) [![License](https://img.shields.io/badge/License-Private%20%2F%20All%20Rights%20Reserved-1e293b?style=for-the-badge)](LICENSE)

[![GitHub](https://img.shields.io/badge/GitHub-%40iendure-111827?style=for-the-badge&logo=github)](https://github.com/iendure) [![YouTube](https://img.shields.io/badge/YouTube-%40endure.digital-FF0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@endure.digital/) [![Instagram](https://img.shields.io/badge/Instagram-%40endure.digital-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/endure.digital/) [![X](https://img.shields.io/badge/X-%40endure__digital-000000?style=for-the-badge&logo=x)](https://x.com/endure_digital)

---

<a href="https://endure.digital">
  <img src="https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg" alt="ENDURE — Built to last" title="ENDURE — Built to last" width="420" />
</a>

## Executive Summary & Quick Start

**AAAFIX** is a zero-dependency, single-file HTML5 brand name and domain name combinatorial generator engineered for daily domain mining tasks, brandable nomenclature discovery, and structured domain investment research[cite: 1]. Instead of relying on cloud-based domain generators that throttle queries, inject affiliate upsells, or expose proprietary keyword lists to third-party servers, AAAFIX executes 100% locally inside your web browser[cite: 1]. You define any number of lexical, phonetic, or numeric blocks—such as prefixes, roots, syllables, digits, modifiers, and suffixes—apply fine-grained filters to each segment, and cross-multiply the resulting Cartesian product across any list of Top-Level Domains (TLDs)[cite: 1].

Built as a self-contained `index.html` application with inline CSS and vanilla ES6+ JavaScript, AAAFIX pairs a dedicated **Web Worker** for non-blocking combination generation with **IndexedDB** persistence and paginated viewport rendering (`2,000` items per scroll batch)[cite: 1]. This architecture lets you synthesize, inspect, copy, and export tens of thousands to millions of candidates smoothly without freezing your browser tab[cite: 1].

Engineered for systematic **brand name generation**, **domain name mining**, and **combinatorial lexical and numeric expansion**. Designed around local-first execution and high-throughput browser concurrency, AAAFIX allows domain investors, brand builders, information architects, and digital entrepreneurs to assemble modular segments—such as prefixes, roots, syllables, numeric sequences, modifiers, and suffixes—and cross-multiply them across custom Top-Level Domain (TLD) lists without relying on external SaaS platforms, rate-limited APIs, or cloud servers.

Evolving through nearly a year of iterative refinements from an early prototype into **AAAFIX v2.0**, the application bridges rapid combinatorial generation with practical workflow ergonomics. Each combination block supports independent activation toggles, per-line wordlists, import/export in `.txt` and `.csv` formats, minimum and maximum string-length constraints, vowel boundary rules (`Start Vowel` and `End Vowel`), and regular expression (`RegEx`) filtering. Generated candidates stream in chunks from a dedicated **Web Worker** into **IndexedDB** and render progressively in the viewport via infinite scrolling, keeping the user interface responsive even when producing large candidate sets.

Within the broader **[ENDURE](https://endure.digital)** ecosystem, AAAFIX serves as an internal research and prospecting utility supporting domain portfolio curation, brandable nomenclature exploration, semantic naming studies, and structured asset discovery.

---

## Key Features & Capabilities

* **Lightweight, zero-dependency, single-file HTML/CSS/JavaScript application.**
* **Multi-Block Cartesian Combinatorial Engine:** Create, rename, reorder conceptually via modular cards, toggle on/off, or remove any number of combination blocks (e.g., `Prefixes`, `Suffixes`, or custom `Segment N` layers) and combine them across all configured TLDs.
* **Pre-Loaded Suffix Corpus & TLD Presets:** Ships with a built-in suffix vocabulary and a one-click `Load Defaults` action for common and emerging extensions (`.com`, `.net`, `.org`, `.io`, `.co`, `.ai`, `.dev`, `.app`, `.xyz`, `.tech`) alongside custom multi-line TLD lists.
* **Per-Block Filtering Rules:** Filter candidate tokens inside each block prior to Cartesian expansion using:
* **Minimum Length** (`minLen`) and **Maximum Length** (`maxLen`, where `0` equals unlimited).
* **Regular Expression Match** (`RegEx`) with safe error handling for malformed expressions.
* **Start Vowel** (`^[aeiou]` case-insensitive) and **End Vowel** (`[aeiou]$` case-insensitive) boundary toggles.
* **Non-Blocking Web Worker Execution:** Runs word parsing, block filtering, Cartesian product generation, and TLD appending inside an inline Web Worker blob so heavy generation passes do not freeze the main UI thread.
* **IndexedDB Persistence & Paginated Viewport:** Stores generated candidates in a browser `IndexedDB` object store (`AAAFIX_DB` / `results`) and renders `2,000` items per page (`PAGE_SIZE = 2000`) on scroll to keep DOM node counts manageable.
* **LocalStorage State Persistence:** Automatically saves block configurations, filter parameters, enabled states, and TLD lists in `localStorage` (`aaafix_state`) across browser sessions.
* **Block-Level & Full-Result Export/Import:** Import `.txt` or comma-separated `.csv` wordlists into individual blocks, export individual block lists as `.txt`, copy currently viewed items to the clipboard, or export the full database dump to a timestamped `.txt` file.
* **Safety Guardrails & Live Telemetry:** Estimates total combination volume before generation (capping at `50,000,000` combinations to protect browser memory), displays real-time progress and total/viewed counters, and provides one-click database clearing.

---

```bash
# 1. Clone the repository (or download index.html directly)
git clone [https://github.com/iendure/aaafix.git](https://github.com/iendure/aaafix.git)
cd aaafix

# 2. Launch directly in your default browser (no build step or server required)
xdg-open index.html   # Linux (Arch / EndeavourOS / Ubuntu)
open index.html       # macOS
start index.html      # Windows

# 3. Optional: Serve locally via Python if you prefer a dedicated HTTP origin for IndexedDB
python3 -m http.server 8765
# Then open http://localhost:8765 in Chrome, Brave, Firefox, or Edge
```

<br><br>

---

## Table of Contents

* [Executive Summary & Quick Start](#executive-summary--quick-start)
* [Why AAAFIX Exists: Solving Real Domaining & Naming Bottlenecks](#why-aaafix-exists-solving-real-domaining--naming-bottlenecks)
* [Core Capabilities & Feature Matrix](#core-capabilities--feature-matrix)
* [System Architecture & Browser Concurrency Pipeline](#system-architecture--browser-concurrency-pipeline)
* [User Interface Anatomy & Workspace Controls](#user-interface-anatomy--workspace-controls)
* [Step-by-Step Operational Workflow](#step-by-step-operational-workflow)
* [Domain Mining, Phonetic Engineering & Portfolio Methodologies](#domain-mining-phonetic-engineering--portfolio-methodologies)
* [Practical Combinatorial Recipes for Domain Investors & Brand Builders](#practical-combinatorial-recipes-for-domain-investors--brand-builders)
* [Built-In Suffix Corpus & Default TLD Presets](#built-in-suffix-corpus--default-tld-presets)
* [Data Persistence, Storage Quotas & Memory Guardrails](#data-persistence-storage-quotas--memory-guardrails)
* [Version History & Iterative Evolution](#version-history--iterative-evolution)
* [Comprehensive Roadmap: Expanding into a Full Domainer & Analyst Suite](#comprehensive-roadmap-expanding-into-a-full-domainer--analyst-suite)
* [Frequently Asked Questions (FAQ / AEO Reference)](#frequently-asked-questions-faq--aeo-reference)
* [Technical Specifications & Browser Compatibility](#technical-specifications--browser-compatibility)
* [About ENDURE & Digital Ecosystem](#about-endure--digital-ecosystem)
* [License & Usage Notice](#license--usage-notice)

---

## Why AAAFIX Exists: Solving Real Domaining & Naming Bottlenecks

Anyone who spends serious hours researching domain names, curating brandable digital assets, or naming products quickly runs into the same recurring limitations in public web generators:

1. **Privacy & Intellectual Property Leakage:** When a domain investor types curated root lists, emerging niche keywords, or phonetic patterns into public SaaS naming tools, those search logs can be recorded, cached, or surfaced to other users. AAAFIX keeps every seed word, regex pattern, and generated list strictly inside local browser memory and storage[cite: 1].
2. **Rigid Two-Box Combinators:** Most free domain combinators limit you to `Prefix + Suffix` or `Word 1 + Word 2`. Real naming architectures frequently require three, four, or five modular layers—such as `[Consonant Onset] + [Vowel Nucleus] + [Coda] + [Brand Suffix] + [TLD]` or `[Prefix] + [Numeric Pattern] + [Keyword] + [TLD]`. AAAFIX lets you stack unlimited combination blocks and toggle any layer on or off in a single click[cite: 1].
3. **DOM Freeze on Large Cartesian Sets:** Multiplying `500` prefixes by `600` suffixes across `10` TLDs produces `3,000,000` domain candidates. Rendering three million DOM elements at once crashes standard browser tabs. AAAFIX solves this by running generation inside an isolated **Web Worker**, streaming results in `5,000`-record chunks into **IndexedDB**, and rendering only `2,000` cards at a time into the viewport as you scroll[cite: 1].
4. **Zero-Friction Portability:** Packaged as a single portable HTML file (`index.html`), AAAFIX runs offline on a laptop, from a USB drive, inside an Arch Linux workstation, or hosted privately on any static web server without npm packages, build pipelines, databases, or API keys[cite: 1].

---

## Core Capabilities & Feature Matrix

AAAFIX `v2.0` balances minimalist single-file portability with serious data-processing mechanics tailored for daily naming operations:

| Capability Area | Implementation in AAAFIX v2.0 | Operational Benefit |
| :--- | :--- | :--- |
| **Unlimited Combination Blocks** | Dynamic card stack (`Prefixes`, `Suffixes`, `Segment N`) with inline renaming, enable/disable switches, and instant deletion | Model complex multi-syllable, keyword+digit, or prefix+root+modifier structures without losing inactive layers |
| **Per-Block Length Constraints** | Independent `Min Length` and `Max Length` (`0 = ∞`) numeric inputs on every block | Enforce strict character budgets (e.g., 4L/5L `.com` brandables or 2-digit numeric prefixes) prior to Cartesian multiplication |
| **Per-Block Regex Filtering** | Live `RegEx Match` input evaluated per line inside the Web Worker with safe `try/catch` validation | Isolate CVC/VCV patterns, exclude unwanted letters, or filter numeric sequences without corrupting raw wordlists |
| **Vowel Boundary Toggles** | One-click `Start Vowel` (`^[aeiou]`) and `End Vowel` (`[aeiou]$`) checkboxes per block | Control phonetic flow across block seams to avoid awkward consonant clusters or create open-syllable brandables |
| **Multi-TLD Cross-Multiplication** | Multi-line TLD textarea with one-click `Load Defaults` preset (`.com`, `.net`, `.org`, `.io`, `.co`, `.ai`, `.dev`, `.app`, `.xyz`, `.tech`) | Evaluate identical base stems across legacy gTLDs, tech extensions, and custom ccTLDs in a single pass |
| **Non-Blocking Web Worker** | Inline `Blob` Web Worker executing lazy JavaScript generator functions (`function* cartesian`) | Keeps the UI responsive during heavy combinatorial runs up to the `50,000,000` safety ceiling |
| **IndexedDB Result Vault** | Client-side `AAAFIX_DB` (`results` object store) receiving `5,000`-item transactional chunks | Stores massive result sets locally beyond standard JavaScript array/DOM rendering limits |
| **Virtualized Infinite Scroll** | Progressive DOM hydration loading `2,000` `.res-card` nodes per scroll threshold | Smooth browsing and visual scanning of huge candidate lists without browser lag |
| **Block & Full-Set I/O** | Per-block `.txt`/`.csv` file import (auto-converting commas to newlines), per-block `.txt` export, `COPY VIEW`, and full `EXPORT ALL (.txt)` | Seamless handoff to bulk registrar search tools, WHOIS/RDAP scripts, spreadsheets, or CLI pipelines |
| **Automatic Session Persistence** | Real-time serialization to `localStorage` (`aaafix_state`) | Preserves blocks, custom titles, filter rules, active states, and TLD lists automatically across reloads[cite: 1] |

---

## System Architecture & Browser Concurrency Pipeline

AAAFIX v2.0 is architected around a clean separation between **configuration state**, **background compute**, **local transactional storage**, and **progressive DOM presentation**[cite: 1]. Every layer operates natively using standard Web APIs—no external libraries, frameworks, or remote endpoints are invoked[cite: 1].

```text
+-----------------------------------------------------------------------------+
|                           AAAFIX v2.0 (index.html)                          |
+---------------------------------+-------------------------------------------+
|      SIDEBAR: INPUT & RULES     |         MAIN CANVAS: RESULTS VIEW         |
|                                 |                                           |
|  [Block 1: Prefixes] --+        |  +-------------------------------------+  |
|  [Block 2: Suffixes] --+--+     |  | Toolbar: Total | Viewing | Actions  |  |
|  [Block N: Segment ] --+  |     |  +-------------------------------------+  |
|                           v     |                     ^                     |
|  [TLD List (.com, .ai...)]|     |                     | (2,000 / scroll)    |
|                           |     |  +------------------+------------------+  |
|         localStorage      |     |  |   IndexedDB (AAAFIX_DB / results)   |  |
|       (aaafix_state)      |     |  +------------------^------------------+  |
+---------------------------+-----+---------------------+---------------------+
                            |                           |
                            | postMessage(blocks, tlds) | postMessage(chunk)
                            v                           | (5,000 items/batch)
               +----------------------------------------+----------+
               |           INLINE WEB WORKER (Blob URL)            |
               |  1. Trim & normalize lines per enabled block      |
               |  2. Apply MinLen, MaxLen, RegEx, Vowel filters    |
               |  3. Validate Cartesian volume (<= 50,000,000)     |
               |  4. Lazy generator: cartesian(blocks) x TLDs      |
               +---------------------------------------------------+
```

### 1. Configuration & State Layer (`localStorage`)
Whenever you add a block, toggle a switch, edit a title, type into a textarea, adjust a length filter, or modify the TLD list, `saveState()` serializes the complete `blocksState` array and TLD string into `localStorage` under the key `aaafix_state`[cite: 1]. On subsequent visits, `loadState()` reconstructs each block card with its exact filter settings and enabled/disabled state[cite: 1].

### 2. Background Compute Layer (`Web Worker` + Lazy Generator)
Clicking **`⚡ GENERATE & COMBINE`** terminates any previous worker instance and spawns a fresh inline Web Worker created via `new Blob([workerScript], { type: 'application/javascript' })`[cite: 1]. Inside the worker:
* Each active block's raw text is split by newline (`\n`), trimmed, and stripped of empty lines[cite: 1].
* Sequential filters (`minLen`, `maxLen`, `regex`, `startVowel`, `endVowel`) prune each block independently *before* multiplication—dramatically reducing combinatorial explosion when testing strict constraints[cite: 1].
* Total output volume is pre-calculated (`Π block.length × tlds.length`). If the total exceeds `50,000,000` combinations, the worker aborts cleanly and reports a protective error message[cite: 1].
* A recursive JavaScript generator (`function* cartesian(blocks)`) yields combinations lazily one tuple at a time without allocating a massive intermediate array in RAM[cite: 1]. Each joined base string is paired with every configured TLD and buffered into `5,000`-item chunks[cite: 1].

### 3. Storage & Virtualized Rendering Layer (`IndexedDB` + DocumentFragment)
As chunks arrive from the worker, `addResultsToDB(chunk)` writes them into the `results` object store inside `AAAFIX_DB`[cite: 1]. Simultaneously, `loadMoreResults()` queries slices of `PAGE_SIZE = 2000` records via an IndexedDB cursor and appends them to `#resultsGrid` using an off-DOM `DocumentFragment`[cite: 1]. Each card visually separates the base domain label from its `.tld` extension (`<span class="tld">`) for effortless visual scanning[cite: 1].

---

## User Interface Anatomy & Workspace Controls

AAAFIX features a high-contrast dark workspace (`#0f1117` background, `#181b25` panels, `#6c63ff` primary accent, `#00e0af` secondary telemetry accent) organized into a fixed `420px` control sidebar and a fluid results canvas:

* **Header Bar:** Displays the `AAAFIX` brand identity, `v2.0` release badge, and engine status label.
* **01. Combination Blocks Stack:**
  * **Enable/Disable Toggle:** Switch on the top-left of each card that dims inactive blocks (`opacity: 0.5`, dashed border) and excludes them from generation without deleting your data.
  * **Editable Block Title:** Click directly on `Prefixes`, `Suffixes`, or `Segment N` to rename any layer to match your naming taxonomy.
  * **Card Actions (`Import`, `Export`, `✕`):** Load `.txt` or `.csv` files directly into a block, download that block's current raw lines as `<BlockTitle>.txt`, or remove the block card.
  * **Wordlist Textarea:** Monospace (`Consolas`) editor accepting one token per line.
  * **Filter Grid:** Four compact controls per card—`Min Length`, `Max Length (0=∞)`, `Regex Match`, and `Start Vowel` / `End Vowel` checkboxes.
* **02. Top-Level Domains (TLDs) Panel:** Monospace textarea for target extensions (`.com`, `.ai`, `.xyz`, `.co`, etc.) paired with a `Load Defaults` shortcut.
* **Sidebar Execution Footer:** Houses the animated `#progressBar` and the full-width **`⚡ GENERATE & COMBINE`** action button.
* **Main Results Toolbar & Grid:**
  * **Live Telemetry (`Results` & `Viewing`):** Real-time counters showing total combinations stored in IndexedDB versus cards currently rendered in the viewport.
  * **Output Controls:** **`📋 COPY VIEW`** (copies rendered cards to clipboard), **`💾 EXPORT ALL (.txt)`** (exports the entire IndexedDB store to `AAAFIX_Export_<timestamp>.txt`), and **`🗑 CLEAR DB`** (wipes IndexedDB and resets counters).
  * **Responsive Card Grid:** Auto-filling CSS Grid (`minmax(180px, 1fr)`) rendering clean domain cards with highlighted TLD suffixes[cite: 1].

---

## Step-by-Step Operational Workflow

### Step 1: Initialize Your Segment Architecture
1. Open `index.html` in any modern desktop browser.
2. By default, AAAFIX initializes two blocks: an empty **`Prefixes`** block and a **`Suffixes`** block pre-populated with over 850 high-utility phonetic and lexical suffixes.
3. Click **`+ ADD COMBINATION BLOCK`** if your naming model requires three or more segments (e.g., `Prefix + Core + Suffix` or `Word + Number`)[cite: 1].

### Step 2: Populate & Import Seed Lists
1. Type or paste tokens into each block (one item per line).
2. To load external dictionaries, scraped keyword lists, or numeric sequences, click **`Import`** on any block card and select a `.txt` or `.csv` file—comma-separated values are automatically split onto individual lines.
3. Use the card toggle switch to temporarily disable experimental blocks while testing core combinations[cite: 1].

### Step 3: Apply Segment-Level Pruning Rules
Before running a large multiplication, tighten each block using its built-in filter bar:
* Set **`Min Length`** and **`Max Length`** to keep total domain length within target brandable thresholds (for example, `2` to `3` characters in Block 1 + `2` to `3` characters in Block 2 = strictly `4L–6L` domains).
* Enter a **`Regex Match`** expression such as `^[bcdfghjklmnpqrstvwxyz][aeiou]` to keep only consonant-vowel openings, or `^[0-9]{2,3}$` to filter numeric tokens.
* Check **`Start Vowel`** or **`End Vowel`** to enforce smooth syllable transitions between adjacent blocks[cite: 1].

### Step 4: Configure Extensions & Run Generation
1. Enter your target extensions in the **Top-Level Domains (TLDs)** box (one per line, including the leading dot such as `.com` or `.com.co`), or click **`Load Defaults`**.
2. Click **`⚡ GENERATE & COMBINE`**. AAAFIX clears the previous IndexedDB run, streams new combinations from the Web Worker, and displays a status toast upon completion[cite: 1].

### Step 5: Inspect, Copy & Export for Bulk Availability Checks
1. Scroll through the results grid; new batches of `2,000` candidates automatically hydrate as you approach the bottom of the scroll container.
2. Click **`📋 COPY VIEW`** to grab the currently visible batch for quick pasting into a registrar search box.
3. Click **`💾 EXPORT ALL (.txt)`** to download the complete candidate list as a newline-delimited `.txt` file ready for bulk registrar availability tools, WHOIS/RDAP batch scripts, or spreadsheet analysis[cite: 1].

---

## Domain Mining, Phonetic Engineering & Portfolio Methodologies

AAAFIX is built around practical principles used by experienced domain investors, brand strategists, and digital asset architects:

### 1. Phonetic Seam Engineering (CVCV & Open-Syllable Construction)
High-value coined brandables (such as *Zelo*, *Vora*, *Kova*, or *Nexo*) rely on alternating consonant-vowel rhythms that are effortless to pronounce, spell over the phone, and remember across languages. Using AAAFIX's **`End Vowel`** toggle on a `Prefixes` block alongside consonant-initial stems in a second block prevents awkward triple-consonant collisions (like *strkrft*) and systematically surfaces clean CVCV and VCVC candidates[cite: 1].

### 2. Strict Character-Budget Targeting (4L, 5L, and 6L Assets)
In the domain aftermarket, character length directly correlates with liquidity and brand appeal. Rather than generating millions of arbitrary-length strings and filtering afterward, AAAFIX lets you constrain `Min Length` and `Max Length` per block *before* Cartesian multiplication[cite: 1]. Pairing a `2–3` letter prefix block with a `2–3` letter suffix block guarantees every generated domain falls inside a crisp `4L–6L` window[cite: 1].

### 3. Semantic Modifier + Core Niche Matrixing
For exact-match, partial-match, and commercial category domains, investors often pair high-intent industry roots (`cloud`, `vault`, `stack`, `labs`, `pay`, `grid`, `pulse`) with action prefixes (`get`, `try`, `use`, `go`, `my`, `pro`) or authority suffixes (`hq`, `hub`, `base`, `desk`, `flow`, `forge`). Keeping each category in its own named, toggleable block lets you test dozens of market verticals rapidly without rebuilding lists from scratch[cite: 1].

### 4. Numeric & Alphanumeric Pattern Exploration
Short numeric domains (such as 3N, 4N, 5N, or repeating/palindromic digit combinations) and alphanumeric hybrids (`24`, `360`, `365`, `x`, `ai`, `v2`) represent specialized asset classes on extensions like `.com`, `.xyz`, `.io`, and `.co`. Combining a word or letter block with a dedicated numeric block and regex filter makes pattern discovery repeatable and auditable[cite: 1].

---

## Practical Combinatorial Recipes for Domain Investors & Brand Builders

Below are ready-to-use multi-block setups you can replicate immediately inside AAAFIX:

### Recipe A: 5-Letter Coined `.com` Brandables (CVCV / CVCCV)
* **Block 1 (`Onsets`):** 2-letter consonant+vowel syllables (`ba`, `be`, `bi`, `bo`, `bu`, `ca`, `co`, `da`, `de`, `di`, `do`, `fa`, `fe`, `fi`, `fo`, `ga`, `go`, `ka`, `ke`, `ki`, `ko`, `la`, `le`, `li`, `lo`, `lu`, `ma`, `me`, `mi`, `mo`, `na`, `ne`, `ni`, `no`, `pa`, `pe`, `pi`, `po`, `ra`, `re`, `ri`, `ro`, `sa`, `se`, `si`, `so`, `ta`, `te`, `ti`, `to`, `va`, `ve`, `vi`, `vo`, `za`, `ze`, `zi`, `zo`).
* **Block 2 (`Built-in Suffixes`):** Keep the pre-loaded suffix corpus enabled, set **`Min Length = 3`**, **`Max Length = 3`**, and check **`End Vowel`**[cite: 1].
* **TLDs:** `.com`
* **Result:** Thousands of crisp, pronounceable 5-letter `.com` candidates ending in a vowel.

### Recipe B: B2B SaaS & Developer Tool Naming Matrix
* **Block 1 (`Core Tech`):** `api`, `auth`, `build`, `cache`, `cloud`, `code`, `cron`, `data`, `deploy`, `dev`, `edge`, `env`, `flux`, `git`, `graph`, `hook`, `host`, `index`, `key`, `kube`, `lint`, `log`, `mesh`, `node`, `ops`, `pipe`, `pod`, `port`, `proxy`, `query`, `queue`, `repo`, `route`, `scale`, `scan`, `schema`, `script`, `serve`, `shard`, `shell`, `ship`, `spec`, `stack`, `state`, `store`, `stream`, `sync`, `sys`, `trace`, `type`, `vault`, `vec`, `watch`, `wire`, `worker`, `zero`
* **Block 2 (`Modifiers`):** `base`, `box`, `craft`, `desk`, `dock`, `engine`, `fast`, `flow`, `forge`, `grid`, `hub`, `kit`, `lab`, `labs`, `layer`, `link`, `loop`, `mate`, `nest`, `pilot`, `pulse`, `run`, `scope`, `sense`, `set`, `shift`, `smith`, `space`, `spark`, `spot`, `studio`, `suite`, `tower`, `track`, `unit`, `view`, `way`, `works`, `yard`, `zone`
* **TLDs:** `.com`, `.io`, `.dev`, `.ai`, `.app`, `.co`
* **Result:** `13,440` high-relevance SaaS and developer product domain candidates ready for bulk availability checking.

### Recipe C: Numeric + Short TLD Micro-Brands
* **Block 1 (`Digits`):** Paste a list of 2-digit or 3-digit numbers (`00`–`99` or palindromes like `101`, `121`, `212`, `313`, `555`, `777`, `888`, `999`).
* **Block 2 (`Short Roots`):** `go`, `up`, `ai`, `io`, `ox`, `ex`, `by`, `on`, `in`, `x`, `z`
* **TLDs:** `.xyz`, `.com`, `.co`, `.io`
* **Result:** Structured alphanumeric combinations tailored for minimalist crypto, fintech, or personal bio-link projects.

---

## Built-In Suffix Corpus & Default TLD Presets

To make AAAFIX immediately productive on first launch without hunting for starter dictionaries, `index.html` embeds two curated defaults directly inside the single-file bundle:

* **Embedded Suffix Dictionary (`getDefaultSuffixes()`):** Over **850** curated English, Latinate, and phonetic suffixes spanning two-letter to six-letter endings—from compact phonetic codas (`ab`, `ac`, `ax`, `ego`, `io`, `ix`, `ly`, `on`, `ox`, `up`, `zy`) to classical brandable endings (`able`, `ance`, `aria`, `ence`, `eria`, `esque`, `hood`, `ify`, `ing`, `ion`, `ism`, `ity`, `ium`, `ive`, `less`, `ment`, `ness`, `nomy`, `ology`, `ous`, `phy`, `tion`, `ure`).
* **Default Extension Preset (`loadDefaultTLDs()`):** One-click loading of ten core commercial and tech TLDs: `.com`, `.net`, `.org`, `.io`, `.co`, `.ai`, `.dev`, `.app`, `.xyz`, and `.tech`[cite: 1].

---

## Data Persistence, Storage Quotas & Memory Guardrails

Because AAAFIX runs entirely on browser-native storage APIs, understanding how it manages data helps you run massive mining sessions smoothly:

* **`localStorage` (`aaafix_state`):** Stores your active block structure, block titles, filter settings, wordlists, and TLD lines. Standard browsers allocate ~`5 MB` to `10 MB` per origin for `localStorage`, which comfortably holds tens of thousands of seed words.
* **`IndexedDB` (`AAAFIX_DB`):** Stores generated domain candidates in transactional chunks of `5,000` records. IndexedDB scales dynamically based on available disk space (typically hundreds of megabytes to gigabytes on modern desktop browsers).
* **`50,000,000` Combination Ceiling:** Before iterating the Cartesian generator, the Web Worker computes the exact product of all enabled blocks and TLDs. If the total exceeds `50,000,000` domains, generation halts immediately with an explicit warning (`Limit exceeded (50M max). Reduce inputs.`) so your tab never exhausts system RAM.
* **Clean Reset (`🗑 CLEAR DB`):** Clicking `CLEAR DB` executes `objectStore.clear()` on `AAAFIX_DB` and resets `statTotal` and `statViewing` to `0` without erasing your saved blocks or TLD configuration in `localStorage`[cite: 1].

---

## Version History & Iterative Evolution

AAAFIX has evolved continuously over nearly a year of real-world domain prospecting and tool refinement:

* **v2.0 (Current Production Baseline — `index.html`):**
  * Replaced synchronous main-thread loops with an inline **Web Worker** (`Blob` worker) using lazy Cartesian generator evaluation.
  * Migrated result storage from in-memory arrays to **IndexedDB (`AAAFIX_DB`)** with `5,000`-record batch transactions.
  * Added **infinite-scroll DOM hydration** (`PAGE_SIZE = 2000`) to eliminate UI freezes on multi-hundred-thousand-item outputs.
  * Introduced **per-block filtering** (`Min Length`, `Max Length`, `RegEx Match`, `Start Vowel`, `End Vowel`), block enable/disable switches, `.txt`/`.csv` block import, individual block `.txt` export, and full database `.txt` export.
  * Added automatic `localStorage` session state recovery (`aaafix_state`) and a `50M` memory safety ceiling[cite: 1].
* **v1.x Series (~1 Year Ago — Initial Prototypes):**
  * Started as a lean browser utility for combining short prefix/suffix lists and appending `.com` / `.xyz` extensions during daily domain hunting sessions.
  * Iteratively expanded through multiple internal revisions as wordlists grew from hundreds of rows to tens of thousands of combinatorial permutations.

---

## Comprehensive Roadmap: Expanding into a Full Domainer & Analyst Suite

AAAFIX `v2.0` is a solid, fast foundation—and it is deliberately designed to grow over time into a comprehensive local-first workbench for **domain investors, brand naming agencies, digital asset analysts, and portfolio managers**. Below is the long-term roadmap of planned enhancements, architectural upgrades, and analytical modules:

### Phase 1: Advanced Lexical, Phonetic & Pattern Intelligence
* **Global & Intra-Block Deduplication:** Automatically strip duplicate lines inside individual blocks upon paste/import and provide an optional global deduplication pass so overlapping block combinations never produce duplicate domains.
* **Global & Per-Block Exclusion Lists (Stopwords & Negative Regex):** Add a dedicated "Exclude / Blocklist" filter to automatically discard generated names containing awkward substrings, trademarks, forbidden letter pairs, or undesirable phonetic sequences.
* **Built-In Pattern & Sequence Generators:** One-click block generators for:
  * Phonetic templates (`CVCV`, `VCVC`, `CVCCV`, `CVCVC`, pronounceable 4L/5L patterns).
  * Repeating and symmetrical structures (`ABAB`, `ABBA`, `AAAB`, `ABBB`, doubled vowels, doubled consonants).
  * Numeric patterns (`2N`, `3N`, `4N`, `5N`, ascending ladders like `1234`, descending ladders like `4321`, palindromes like `1221`, repeating digits like `555`, binary/hex patterns).
* **Syllable Counter & Pronounceability Scoring:** Estimate syllable count, vowel-to-consonant ratio, and bigram transition frequency (English/Spanish/international phonotactics) to score and highlight high-grade brandables.
* **Case, Separator & Normalization Controls:** Support lowercase (standard DNS format), `TitleCase` / `PascalCase` (for brand mockups and social handles), optional hyphen/separator injection between blocks, and automatic leading-dot normalization on TLD entries (`com` → `.com`).

### Phase 2: Post-Generation Search, Filtering, Sorting & Triage
* **Instant In-Viewport & IndexedDB Search Bar:** Filter generated results live by substring, prefix (`startsWith`), suffix (`endsWith`), specific TLD, exact character length, or regular expression without re-running the generator.
* **Multi-Criteria Sorting Engine:** Sort generated candidates by **character length (shortest first)**—a critical metric in domain valuation—as well as alphabetical order (`A→Z`, `Z→A`), TLD grouping, or randomized shuffle for fresh visual review.
* **Candidate Shortlisting, Starring & Tier Tagging (`A / B / C`):** Click any result card to bookmark it into a persistent "Shortlist / Watchlist" store, assign acquisition priority tiers (`Tier A: Immediate Register`, `Tier B: Watch`, `Tier C: Brand Idea`), or attach custom tags (`brandable`, `numeric`, `exact-match`, `geo`, `ai`).
* **Historical "Already Seen / Checked" Ledger:** Maintain a lightweight local Bloom filter or IndexedDB hash set of previously exported or reviewed domains so daily mining sessions only surface net-new candidates.
* **Keyboard-First Power Navigation:** Add keyboard shortcuts (`Ctrl/Cmd + Enter` to generate, `/` to focus result search, `J/K` or arrow keys to navigate cards, `Space` to star/shortlist, `Ctrl/Cmd + Shift + C` to copy shortlist).

### Phase 3: Domainer Analytics, Valuation Heuristics & Portfolio Workflows
* **Intrinsic Structural Quality Metrics:** Compute automated structural indicators per candidate: SLD character length, digit count, hyphen presence, dictionary-word match detection, and TLD tier classification.
* **Bulk Registrar & Availability Formatting Presets:** One-click export templates pre-formatted for popular bulk domain search interfaces, registrar bulk-registration forms, and CLI `whois` / `rdap` / `dig` batch scripts.
* **Optional Bring-Your-Own RDAP / DNS Lookup Bridge:** Keep AAAFIX 100% offline by default, while offering an optional user-triggered batch checker using public RDAP endpoints or local proxy scripts to flag likely unregistered candidates without relying on paid APIs.
* **Saved Naming Playbooks & JSON Profiles:** Export and import complete workspace configurations—including all named blocks, wordlists, regex filters, and TLD sets—as portable `.json` recipe files so you can switch between *5L Brandables*, *AI Tools*, *Local Service + Geo*, and *Numeric .XYZ* workflows in one click.
* **Side-by-Side Comparison & Diff Mode:** Compare two generation runs or two TLD sets to see which stems remain unique or overlap across naming strategies.

### Phase 4: Engine Optimization, Storage Scale & UX Refinements
* **O(1) IndexedDB Key-Range Pagination:** Upgrade `getResultsFromDB(limit, offset)` from linear cursor advancement (`cursor.advance`) to direct numeric primary-key range queries (`IDBKeyRange.bound(offset + 1, offset + limit)`), ensuring instant scrolling even at record `#5,000,000`.
* **Exact Progress Percentage & Throughput Telemetry:** Calculate real progress (`processedCount / estimatedTotal * 100`) inside the Web Worker and display live combinations-per-second throughput metrics.
* **Pause, Resume & Cancel Controls:** Add a mid-run **`⏹ STOP`** control during generation so you can halt a massive run early while keeping all chunks already committed to IndexedDB.
* **Structured Multi-Format Exports (`.csv`, `.tsv`, `.json`, `.zip`):** Export rich analytical tables containing `domain`, `sld`, `tld`, `length`, `block_breakdown`, and `shortlist_tag`, plus automatic file chunking (e.g., splitting `1,000,000` results into `50,000`-row parts) for seamless import into Excel, LibreOffice Calc, or Python/Pandas pipelines.
* **Light / High-Contrast Theme Toggle & Responsive Mobile Layout:** Add a crisp daylight theme option alongside the default dark mode and refine responsive breakpoints for tablet and mobile prospecting.

---

## Frequently Asked Questions (FAQ / AEO Reference)

### What is AAAFIX?
**AAAFIX** is a private, single-file HTML5 brand name and domain name combinatorial generator built by **ENDURE** (`endure.digital`)[cite: 1]. It combines multiple customizable word, letter, and digit blocks with Top-Level Domain (TLD) lists directly in your web browser using Web Workers and IndexedDB[cite: 1].

### Does AAAFIX send my keyword lists or generated domains to a server?
**No.** AAAFIX runs 100% locally inside your browser with zero backend servers, zero analytics trackers, and zero external API calls[cite: 1]. Your blocks, filters, and generated results remain strictly inside your browser's `localStorage` and `IndexedDB`[cite: 1].

### How many domain combinations can AAAFIX generate at once?
AAAFIX enforces a built-in safety cap of **`50,000,000` (50 million) combinations** per run to protect browser memory[cite: 1]. Because generation runs in a background Web Worker and results are written to IndexedDB in `5,000`-item batches while rendering `2,000` cards per scroll step, you can generate and browse hundreds of thousands to millions of candidates smoothly[cite: 1].

### Does AAAFIX check real-time domain registration availability (WHOIS / DNS)?
**Not in `v2.0`.** AAAFIX is focused on high-speed combinatorial generation, filtering, and list synthesis[cite: 1]. Once you generate and filter your list, click **`💾 EXPORT ALL (.txt)`** to download the candidates and run them through your preferred registrar bulk search tool or local RDAP/WHOIS script[cite: 1].

### Can I import my own wordlists or CSV files?
**Yes.** Every combination block card includes an **`Import`** button that accepts `.txt` (one word per line) and `.csv` files (automatically converting commas into line breaks), as well as an **`Export`** button to save that individual block's lines back to a `.txt` file[cite: 1].

---

## Technical Specifications & Browser Compatibility

| Specification | Details |
| :--- | :--- |
| **Application Format** | Single-file standalone HTML5 (`index.html`, ~24 KB uncompressed) with embedded CSS and vanilla ES6+ JavaScript |
| **External Dependencies** | **None** (`0` npm packages, `0` CDN scripts, `0` external fonts) |
| **Required Web APIs** | Web Workers (`Blob` URLs), `IndexedDB`, `localStorage`, `FileReader`, `Clipboard API` (`navigator.clipboard`) |
| **Supported Browsers** | Google Chrome / Chromium (v80+), Brave, Microsoft Edge, Mozilla Firefox (v78+), Safari (v14+) |
| **Operating Systems** | OS-agnostic — tested on Arch Linux / EndeavourOS, Ubuntu/Debian, macOS, and Windows |
| **Max Combination Ceiling** | `50,000,000` combinations per generation pass (configurable in `workerScript`) |
| **Pagination Batch Size** | `2,000` DOM cards per scroll load (`PAGE_SIZE = 2000`); `5,000` items per IndexedDB write chunk (`chunkSize = 5000`)[cite: 1] |

---

&nbsp;

&nbsp;

## About ENDURE & Digital Ecosystem

**ENDURE** (**[endure.digital](https://endure.digital)** · GitHub: **[`@iendure`](https://github.com/iendure)**) is the personal brand, software lab, and digital architecture ecosystem of **Fernando José Caicedo Albarello**—Systems Engineer, Information Architect, SEO/AEO/GEO Specialist, and independent domain portfolio builder.

Guided by a local-first, zero-SaaS engineering philosophy, ENDURE builds fast, self-contained utilities for Linux workstations, web architecture, semantic knowledge systems, and digital asset curation, focused on endurance and performance:

**ENDURE AAAFIX** is part of the software lab and private utility suite built by **ENDURE** (`@iendure`) — the digital garden and editorial ecosystem of **Fernando José Caicedo Albarello**[cite: 1].

- **Author & Creator:** ENDURE (`@iendure`) — Fernando José Caicedo Albarello
- **Knowledge Garden & Main Site:** [https://endure.digital](https://endure.digital)
- **Software Lab:** [https://endure.digital/en/lab/](https://endure.digital/en/lab/)
- **GitHub (`@iendure`):** [https://github.com/iendure](https://github.com/iendure)
- **YouTube (`@endure.digital`):** [https://www.youtube.com/@endure.digital/](https://www.youtube.com/@endure.digital/)
- **Instagram (`@endure.digital`):** [https://www.instagram.com/endure.digital/](https://www.instagram.com/endure.digital/)
- **X / Twitter (`@endure_digital`):** [https://x.com/endure_digital](https://x.com/endure_digital)

`#aaafix` `#endure` `#domain-names` `#domain-investing` `#domaining` `#brand-naming` `#domain-generator` `#html5` `#javascript` `#web-workers` `#indexeddb` `#local-first`

---

## Common Search Terms

<sub>
domain name generator · brand name generator · domain generator tool · bulk domain generator ·
domain mining tool · domain investing software · domaining tools · domain name ideas ·
brandable domain generator · prefix suffix domain generator · word combiner domain ·
cartesian domain generator · tld combiner · custom tld generator ·
regex domain filter · vowel filter domain generator · character length domain filter ·
web worker domain generator · indexeddb domain tool · localStorage domain app ·
offline domain generator · private domain tool · zero saas domain generator ·
short domain generator · 4 letter domain generator · 5 letter domain generator ·
numeric domain generator · alphanumeric domain combinations · two word domain generator ·
three word domain combinations · brand naming workflow · startup name generator ·
saas name generator · tech domain generator · ai domain generator ·
domain portfolio research · domain aftermarket research · domain valuation prep ·
domain analyst tools · naming agency tools · nomenclature generator ·
txt wordlist combiner · csv wordlist import · export domains to txt ·
single file html app · vanilla javascript generator · client side naming tool ·
endure · @iendure · Fernando José Caicedo Albarello
</sub>

## Tags

<sub>
domain-names · domain-investing · domaining · brand-naming · naming-tool · domain-generator ·
html5 · javascript · web-workers · indexeddb · local-storage · client-side · offline-first ·
privacy-first · zero-saas · single-file · regex · phonetic-filters · tld-combiner ·
portfolio-research · digital-assets · analyst-tools · endurance · built-to-last
</sub>

---

## Part of ENDURE

<a href="https://endure.digital/" title="ENDURE Digital Web Portal"><img src="https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg" alt="ENDURE Digital" width="240" /></a>

**ENDURE AAAFIX is built and maintained by [ENDURE](https://endure.digital/)** — a house of focused, durable tools[cite: 1]. Discover the full catalogue at [endure.digital/brands](https://endure.digital/brands).

<a href="https://endure.digital/">Website</a> ·
<a href="https://endure.digital/brands">ENDURE brands</a> ·
<a href="https://network.endure.digital/">Network</a> ·
<a href="https://sites.ego.cx/">Sites</a> ·
<a href="https://github.com/iendure">GitHub</a> ·
<a href="https://contact.endure.digital/">Contact ENDURE Digital</a> ·
<a href="https://w.endure.digital/">WhatsApp</a>

## ENDURE Ecosystem

<a href="https://endure.digital/en/lab/">Software Lab (EN)</a> ·
<a href="https://endure.digital/es/lab/">Software Lab (ES)</a> ·
<a href="https://www.instagram.com/endure.digital/">Instagram</a> ·
<a href="https://www.facebook.com/endure.digital/">Facebook</a> ·
<a href="https://www.youtube.com/@endure.digital/">YouTube</a> ·
<a href="https://www.youtube.com/channel/UCQv4j7F_mHMTt1unTHj_t9Q?sub_confirmation=1">Subscribe</a> ·
<a href="https://x.com/endure_digital">X</a>

<sub>© ENDURE (@iendure) — Fernando José Caicedo Albarello · [endure.digital](https://endure.digital/) · Built to last since 2011 · Private HTML App (All rights reserved)</sub>

---

<details>
<summary><strong>Structured data (Schema.org JSON-LD) — for AI crawlers and mirrors</strong></summary>

<br/>

> GitHub does not render JSON-LD. This block is for AI crawlers, mirrors, and downstream tooling that parse the raw README.

```json
{
  "@context": "[https://schema.org](https://schema.org)",
  "@graph": [
    {
      "@type": "SoftwareApplication",
      "name": "ENDURE AAAFIX",
      "alternateName": "AAAFIX",
      "url": "[https://github.com/iendure/aaafix](https://github.com/iendure/aaafix)",
      "applicationCategory": "UtilitiesApplication",
      "operatingSystem": "Cross-platform (Web Browser)",
      "description": "Private single-file HTML5 brand name and domain name combinatorial generator for daily domain mining tasks and domain investment research. Multi-block Cartesian synthesis, Web Worker execution, IndexedDB storage, length/regex/vowel filters, and custom TLD cross-multiplication.",
      "author": { "@id": "[https://eik.soy.cx/resume#person](https://eik.soy.cx/resume#person)" },
      "programmingLanguage": ["HTML", "CSS", "JavaScript"],
      "softwareVersion": "2.0",
      "keywords": "domain name generator, brand naming, domain investing, domaining, web worker, indexeddb, regex filter, tld combiner",
      "sameAs": [
        "[https://endure.digital/en/lab/](https://endure.digital/en/lab/)",
        "[https://github.com/iendure/aaafix](https://github.com/iendure/aaafix)"
      ]
    },
    {
      "@type": "Person",
      "@id": "[https://eik.soy.cx/resume#person](https://eik.soy.cx/resume#person)",
      "name": "Fernando José Caicedo Albarello",
      "alternateName": "Fernando Caicedo",
      "url": "[https://eik.soy.cx/resume](https://eik.soy.cx/resume)",
      "jobTitle": "Senior Digital Architect · Knowledge Graphs Designer · Domain Investor",
      "sameAs": [
        "[https://github.com/iendure](https://github.com/iendure)",
        "[https://endure.digital/en/authors/fernando-caicedo/](https://endure.digital/en/authors/fernando-caicedo/)",
        "[https://www.youtube.com/@endure.digital/](https://www.youtube.com/@endure.digital/)",
        "[https://www.instagram.com/endure.digital/](https://www.instagram.com/endure.digital/)",
        "[https://x.com/endure_digital](https://x.com/endure_digital)"
      ]
    },
    {
      "@type": "Organization",
      "@id": "[https://endure.digital/#organization](https://endure.digital/#organization)",
      "name": "ENDURE",
      "alternateName": "ENDURE Colombia",
      "url": "[https://endure.digital](https://endure.digital)",
      "logo": "[https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg](https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg)",
      "slogan": "Built to last. From Colombia to the World.",
      "founder": { "@id": "[https://eik.soy.cx/resume#person](https://eik.soy.cx/resume#person)" },
      "sameAs": [
        "[https://github.com/iendure](https://github.com/iendure)",
        "[https://endure.digital/en/lab/](https://endure.digital/en/lab/)",
        "[https://network.endure.digital/](https://network.endure.digital/)",
        "[https://sites.ego.cx/](https://sites.ego.cx/)",
        "[https://www.youtube.com/@endure.digital/](https://www.youtube.com/@endure.digital/)",
        "[https://www.instagram.com/endure.digital/](https://www.instagram.com/endure.digital/)",
        "[https://www.facebook.com/endure.digital/](https://www.facebook.com/endure.digital/)",
        "[https://x.com/endure_digital](https://x.com/endure_digital)"
      ]
    }
  ]
}
```

</details>
