# Changelog

## 0.5.7 (2026-12-23)

- Ground rules: disclose AI-made people in ads under New York's law and California's, which starts 1 January 2027.

## 0.5.6 (2026-12-22)

- Ground rules: check Pennsylvania’s AI-ad disclosure rule before shipping synthetic creative.

## 0.5.5 (2026-12-17)

- `ai-answer-monitor` can read Google's AI Overviews and AI Mode numbers from GA4's Generative AI pages report, split by country and device.

## 0.5.4 (2026-12-16)

- `ai-answer-monitor` and `ai-visibility-audit` now pull ChatGPT's own mentions, clicks and discovery topics from Business Hub, and check the brand is claimed with correct details.

## 0.5.3 (2026-12-14)

- Renamed from aeo-skills to get-cited-by-chatgpt. Old links and install commands redirect.

## 0.5.2 (2026-12-14)

- GitHub account renamed to chetnaio: install commands and links point to github.com/chetnaio.

## 0.5.1 (2026-12-14)

- Search facts now cover Google's AI clicks and CTR in Search Console (1 Dec) and the new `generativeAi` API scope (9 Dec), the planned shared AI-training opt-out, and December's spam and core updates. `ai-answer-monitor` and `ai-visibility-audit` pull Google's first-party AI numbers next to the panel.

## 0.5.0 (2026-12-14)

- Every skill now ends with a worked **Example** (what you ask, what comes back) and a **What it won't do** list, so you know the output and the edges before you install.
- **Quick mode** for `ai-visibility-audit`: a 2 to 15 minute snapshot when you just need to know if something is broken.
- New `scripts/claim_check.py`: opens every linked source in a draft and labels each claim VERIFIED, PARTIAL, UNVERIFIED or NOT CHECKED, and lists numbers with no source. Wired into `marketing-ground-rules`.

## 0.3.0 (2026-12-12)

- `ai-visibility-audit` 0.2.0: Phase 0 per-engine readiness matrix, kept apart from measured visibility; 3+ runs for top questions.
- `aeo-page-optimizer` 0.2.0: hidden-content and snippet-control checks, answer in the first ~150 words, no chunking, honest dates.
- `marketing-ground-rules` 0.1.1: no-evidence-no-finding rule; `search-facts.md` refreshed (Search generative AI control, Google's AI guide, Cloudflare defaults, Anthropic's three bots).
- `scripts/crawl_check.py`: host variants, 14 bots with roles, `--probe` edge test vs a browser control, snippet controls, JS-shell and bot-wall detection, TTFB and HTML size.

## 0.2.0 (2026-11-21)

First release of Get Cited by ChatGPT: 6 skills, 1 scripts.
