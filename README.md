<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img alt="Ali Abbas, full-stack, mobile and AI engineer in Melbourne. I turn messy information into products people rely on. Shia Library: ~360k hadith records ingested, 81 books published live, 4,900+ automated tests, 91% of claims grounded on a 30-question eval, live on web, iOS and Android." src="assets/banner-light.png" width="100%">
</picture>

<p align="center">
  <a href="https://alimuhammadi.com"><img alt="Portfolio: alimuhammadi.com" src="https://img.shields.io/badge/Portfolio-alimuhammadi.com-11695f?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/aliabbas-muhammadi"><img alt="LinkedIn: aliabbas-muhammadi" src="https://img.shields.io/badge/LinkedIn-aliabbas--muhammadi-0b4f47?style=for-the-badge"></a>
  <a href="mailto:ali@alimuhammadi.com"><img alt="Email: ali@alimuhammadi.com" src="https://img.shields.io/badge/Email-ali%40alimuhammadi.com-0b4f47?style=for-the-badge"></a>
</p>

## Hi, I'm Ali

Full-stack, mobile and AI engineer in Melbourne, finishing an IT & Commerce double degree at Monash University. I build search and AI systems end to end and measure them: answers that cite their source or abstain, semantic caches checked for wrong hits rather than just hit rate, and offline-first apps that never show a half-downloaded book.

Right now I run [Shia Library](https://shialibrary.com), a search platform over ~360,000 ingested hadith records (81 books published so far), live on the web, the App Store and Google Play from one backend I designed, built and operate alone.

## Featured work

<table>
<tr>
<td width="50%" valign="top">

<h3><a href="https://alimuhammadi.com/work/shia-library">Shia Library</a></h3>

<sub>Solo · live on web, iOS and Android</sub><br>
Diacritic-insensitive Arabic, English full-text and semantic search, fused with RRF, plus a cited Ask in beta that grounds 91% of claims on a 30-question eval. One Supabase backend serves the web and offline-first React Native apps with native Swift and Kotlin modules.

<a href="https://alimuhammadi.com/work/shia-library">Case study</a> · <a href="https://alimuhammadi.com/work/shia-library-mobile">Mobile case study</a> · <a href="https://shialibrary.com">Live site</a>

<sub>Next.js · Supabase · pgvector · Claude · React Native · Swift · Kotlin</sub>

</td>
<td width="50%" valign="top">

<h3><a href="https://alimuhammadi.com/work/citation-rag">Citation-Grounded RAG</a></h3>

<sub>Solo · public demo</sub><br>
Hybrid BM25 and embedding retrieval, answered by Claude with native citations, so every sentence links to its exact source span. It abstains when the corpus can't support an answer. Recall@5 0.91 and faithfulness 1.00 (Claude judge) on a 22-question golden set, with the recall gate in CI.

<a href="https://ask.alimuhammadi.com">Live demo</a> · <a href="https://github.com/aliabbas-muhammadi/citation-rag">Code</a> · <a href="https://alimuhammadi.com/work/citation-rag">Case study</a>

<sub>Next.js · TypeScript · Claude · OpenAI embeddings</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3><a href="https://alimuhammadi.com/work/llm-gateway">LLM Gateway (Veritas)</a></h3>

<sub>Solo · public playground</sub><br>
On a 75-pair adversarial set, 13 of 25 semantic cache hits were wrong. The two-stage guard blocked all 13, but the cache still missed 19 of 31 valid matches. Run <code>npm run eval -- --explain</code> to inspect each decision without API keys.

<a href="https://gateway.alimuhammadi.com">Live demo</a> · <a href="https://github.com/aliabbas-muhammadi/veritas">Code</a> · <a href="https://alimuhammadi.com/work/llm-gateway">Case study</a>

<sub>Next.js · TypeScript · Claude Haiku · OpenTelemetry</sub>

</td>
<td width="50%" valign="top">

<h3><a href="https://alimuhammadi.com/work/judgelab">Judgelab</a></h3>

<sub>Solo · open source (MIT)</sub><br>
How reliable is LLM-as-a-judge? Reproduces GPT-4-vs-human agreement on MT-Bench over 1,814 comparisons and adds what the original left out: chance-corrected Cohen's κ with bootstrap CIs (0.767 on decisive cases, 0.505 with ties), read against the human–human ceiling (α 0.485). Keyless, and re-derived byte-for-byte in CI.

<a href="https://github.com/aliabbas-muhammadi/judgelab">Code</a> · <a href="https://alimuhammadi.com/work/judgelab">Case study</a>

<sub>Python · NumPy · SciPy · pytest</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3><a href="https://alimuhammadi.com/work/polarity">Polarity</a></h3>

<sub>Solo · ML research, source release</sub><br>
A 184M-parameter DeBERTa-v3 cross-encoder that decides whether two queries can share a cached answer. It recalled 31/31 equivalent pairs with 2/44 false accepts on an author-created 75-pair target set; weak MRPC transfer (ROC-AUC 0.640) is reported, not hidden.

<a href="https://github.com/aliabbas-muhammadi/polarity">Code</a> · <a href="https://alimuhammadi.com/work/polarity">Case study</a>

<sub>Python · PyTorch · Transformers</sub>

</td>
<td width="50%" valign="top">

<h3><a href="https://alimuhammadi.com/work/engram">Engram</a></h3>

<sub>Solo · in progress</sub><br>
Bitemporal memory for agents: every fact records when it became true and when it was learned, and conflicts resolve by named, logged rules instead of last-write-wins. 0/7 stale answers against 4/7 for an append-only memory on a small, hand-written benchmark.

<a href="https://github.com/aliabbas-muhammadi/engram">Code</a> · <a href="https://alimuhammadi.com/work/engram">Case study</a>

<sub>TypeScript · node:sqlite · SQLite FTS5</sub>

</td>
</tr>
</table>

## Try it live

| Project | What you can do | Open |
| --- | --- | --- |
| [Shia Library](https://alimuhammadi.com/work/shia-library) | Search 81 books of hadith in Arabic or English, with or without diacritics. The iOS and Android apps keep downloaded books readable offline. | [Open](https://shialibrary.com)<br>[App&nbsp;Store](https://alimuhammadi.com/go/shia-library/ios)<br>[Google&nbsp;Play](https://alimuhammadi.com/go/shia-library/android) |
| [Citation-Grounded RAG](https://alimuhammadi.com/work/citation-rag) | Ask about the U.S. Constitution, the Bill of Rights or the Federalist Papers. Every sentence links to the passage it came from, and a question the documents can't answer gets no answer rather than a guess. | [Ask&nbsp;it](https://ask.alimuhammadi.com) |
| [LLM Gateway (Veritas)](https://alimuhammadi.com/work/llm-gateway) | A keyless offline playground: ask a question, repeat it word for word and see the exact cache answer it, with live metrics. The semantic cache and guard results come from the evaluation in the repo. | [Try&nbsp;it](https://gateway.alimuhammadi.com) |

## Open-source contributions

[**TC39 Test262**](https://github.com/tc39/test262/pull/5224) · I traced five date tests to a time zone assumption, checked the fix across 418 zones in Node and [verified it on seven JavaScript engines](https://github.com/tc39/test262/actions/runs/49669248144). I also [fixed a `matchAll` test](https://github.com/tc39/test262/pull/5228) that passed even when the engine threw before reading the property it was meant to check.

[**FormatJS**](https://github.com/formatjs/formatjs/pull/8690) · I fixed a base-10 logarithm in its decimal library that came out 1 too low for every number with exactly 16 significant digits. I compared the fix with `Math.log10` on 21,000 random numbers and found no differences.

[**CrossHair**](https://github.com/pschanely/CrossHair/pull/788) · It searches for inputs that break Python code. I fixed standard library calls that crashed it or behaved differently from real Python, in `math`, [`functools`](https://github.com/pschanely/CrossHair/pull/790), and [`hashlib` and `hmac`](https://github.com/pschanely/CrossHair/pull/789). All three were tested on Python 3.10 to 3.15.

[**last30days**](https://github.com/mvanhorn/last30days-skill/pull/1852) · I fixed a SQL query where one frequently seen link could fill all six results. A regression test reproduces it with eight searches.

[**docassemble**](https://github.com/jhpyle/docassemble/pull/1033) · I traced a database pool error to an OCR task calling itself. In a local reproduction, the fix returned both pages of text in order using one application context.

[**LiteLLM**](https://github.com/BerriAI/litellm/pull/57554) · The maintainer credited [my fix](https://github.com/BerriAI/litellm/pull/57349) for a Prometheus metric that counted pre-call guardrail time as proxy overhead. I also [co-authored the correction](https://github.com/BerriAI/litellm/pull/59340) to its help text. The histogram records seconds, but the description said milliseconds.

[**Ethereum.org**](https://github.com/ethereum/ethereum-org-website/pull/19652) · I [reported broken links](https://github.com/ethereum/ethereum-org-website/issues/19089) in the developer docs. The maintainers fixed the one that still applied and credited me.

<!-- CONTRIBUTIONS:START -->
Merged pull requests across **9 repositories** — **15 contributions** and counting.

| Repository | Stars | PRs | Latest |
| --- | --- | --- | --- |
| [**last30days-skill**](https://github.com/mvanhorn/last30days-skill) | ⭐ 89.4k | 1 | [#1852](https://github.com/mvanhorn/last30days-skill/pull/1852) — fix(library): limit store search by finding, not per… |
| [**recharts**](https://github.com/recharts/recharts) | ⭐ 28k | 2 | [#7653](https://github.com/recharts/recharts/pull/7653) — docs: fix dead UMD install links in README |
| [**formatjs**](https://github.com/formatjs/formatjs) | ⭐ 14.8k | 1 | [#8690](https://github.com/formatjs/formatjs/pull/8690) — fix(@formatjs/bigdecimal): correct log10 of numbers … |
| [**folium**](https://github.com/python-visualization/folium) | ⭐ 7.4k | 2 | [#2607](https://github.com/python-visualization/folium/pull/2607) — Draw the rest of the map when HeatMapWithTime has no… |
| [**docx**](https://github.com/dolanmiu/docx) | ⭐ 6k | 1 | [#4179](https://github.com/dolanmiu/docx/pull/4179) — fix: write cell margins of 0 for a cell padding of 0… |
| [**test262**](https://github.com/tc39/test262) | ⭐ 2.9k | 2 | [#5228](https://github.com/tc39/test262/pull/5228) — Check that String.prototype.matchAll reads a non-cal… |
| [**typeguard**](https://github.com/agronholm/typeguard) | ⭐ 1.8k | 1 | [#697](https://github.com/agronholm/typeguard/pull/697) — Resolve PEP 695 type parameters in `@typechecked` |
| [**CrossHair**](https://github.com/pschanely/CrossHair) | ⭐ 1.4k | 4 | [#813](https://github.com/pschanely/CrossHair/pull/813) — Keep symbolic fields when converting objects to floa… |
| [**docassemble**](https://github.com/jhpyle/docassemble) | ⭐ 1k | 1 | [#1033](https://github.com/jhpyle/docassemble/pull/1033) — Fix infinite recursion in ocr_finalize background ta… |
<!-- CONTRIBUTIONS:END -->

<!-- INREVIEW:START -->
**In review:** [swift-algorithms #304](https://github.com/apple/swift-algorithms/pull/304) · [litellm #37272](https://github.com/BerriAI/litellm/pull/37272) · [cheerio #6011](https://github.com/cheeriojs/cheerio/pull/6011) · [deepeval #3073](https://github.com/confident-ai/deepeval/pull/3073) · [deepeval #4207](https://github.com/confident-ai/deepeval/pull/4207) · [drizzle-orm #6142](https://github.com/drizzle-team/drizzle-orm/pull/6142) · [markdown-it-py #566](https://github.com/executablebooks/markdown-it-py/pull/566) · [ufoLib2 #485](https://github.com/fonttools/ufoLib2/pull/485) · [docassemble #1035](https://github.com/jhpyle/docassemble/pull/1035) · [captum #2024](https://github.com/meta-pytorch/captum/pull/2024) · [Ax #5391](https://github.com/meta/Ax/pull/5391) · [jscodeshift #786](https://github.com/meta/jscodeshift/pull/786) · [prophet #2850](https://github.com/meta/prophet/pull/2850) · [peggy #711](https://github.com/peggyjs/peggy/pull/711) · [h2 #1414](https://github.com/python-hyper/h2/pull/1414) · [react-native #60910](https://github.com/react/react-native/pull/60910) · [RecBole #2262](https://github.com/RUCAIBox/RecBole/pull/2262)
<!-- INREVIEW:END -->

## Stack

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB">
  <img alt="Expo" src="https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white">
  <img alt="Claude" src="https://img.shields.io/badge/Claude-D97757?style=flat&logo=claude&logoColor=white">
  <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-412991?style=flat">
  <img alt="Vercel" src="https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white">
</p>

---

<sub>Melbourne, Australia · Full Australian work rights, no sponsorship required · Open to software, mobile, AI and platform engineering internships and graduate roles.</sub>
