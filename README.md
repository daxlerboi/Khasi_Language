# Khasi Language Knowledge Base

A source-tracked, verification-first knowledge base intended to improve **KhasiGPT**'s understanding and generation of Khasi (Ka Ktien Khasi).

## Goals

1. Support everyday conversational Khasi and formal/educational Khasi.
2. Preserve trustworthy vocabulary, grammar, usage examples, translations and cultural context.
3. Record provenance, dialect/variety, licensing and human-review status for every imported item.
4. Make the corpus usable by search/RAG now and future evaluation or model adaptation later.

**Important:** This repository is a research and data-governance foundation. It does not claim that all Khasi grammar has been exhaustively documented or that the current records are native-speaker validated. No bulk third-party corpus has been copied into this repository.

## Repository map

- `research/language_profile.md` — language overview and research priorities.
- `research/rag_design.md` — model-first ingestion, retrieval and live web research architecture.
- `research/data_resources_and_acquisition.md` — corpus inventory, access conditions and responsible acquisition priorities.
- `sources/source_registry.json` — discovered resources, what they contain, and access/licensing cautions.
- `data/README.md` — data contribution rules and record schema.
- `data/lexicon.template.json` — empty lexicon template.
- `data/sentences.template.jsonl` — empty parallel-sentence template.
- `governance/licensing.md` — reuse and attribution policy.
- `evaluation/README.md` — test-set plan for translation and conversational Khasi.

## First research findings

- The **Tham Khasi annotated corpus** is documented as 4,386 sentences, 83,312 words and 5,465 word types, manually POS-tagged with the BIS tagset. Its record points to ELRA; access and redistribution terms must be checked with ELRA/rightsholder before importing data.
- **Arunodaya** is a collaborative Khasi–Hindi–English–Thai pilot dictionary reported to contain about 3,000 curated entries. Its developers explicitly note that the pilot may contain imperfections. Treat entries as candidate evidence, not unquestionable ground truth.
- **Khasi Digital Resources Project (KhasiDRP)** is a volunteer digitalisation effort for a Khasi–Khasi dictionary.
- **Bharatavani** lists multiple Khasi dictionary resources, including learner and bilingual dictionaries. Check each item's own terms before reuse.
- **Project BoLI** publishes Khasi speech/transcription/translation previews and describes a larger research dataset. Its public showcase identifies CC BY-NC-SA 4.0 for the preview; the full dataset has separate access conditions. Do not assume the preview licence covers the full dataset.
- **Khasi monolingual dataset (India Data)** reports over 203,000 sentences and approximately 15 million tokens; its user agreement and source terms must be checked before use.
- **Bapyn English–Khasi parallel corpus** reports 70,065 sentence pairs and a CC BY-NC 4.0 licence, with gated access conditions. This is not automatically suitable for a commercial service.

See the source registry for URLs and notes.

## Data quality principles

- Never invent Khasi translations and label them verified.
- Keep original spelling and punctuation; do not silently normalize.
- Separate Standard/formal usage from conversational usage and regional varieties where evidence supports a distinction.
- Keep literal translation separate from natural/idiomatic translation.
- Store source, licence, collection date, confidence and reviewer status.
- Mark machine-generated or machine-translated material as such.
- Require a fluent Khasi reviewer for records marked `verified`.
- Do not ingest copyrighted books, newspapers, dictionaries or corpora wholesale without permission or a compatible licence.

## Suggested statuses

`candidate` → `needs_review` → `reviewed` → `verified`

A record can also be `rejected` or `restricted`. RAG should prioritize verified records and clearly qualify lower-confidence evidence.

## Contributing

Read [data/README.md](data/README.md) and [governance/licensing.md](governance/licensing.md) before adding material. Prefer small, well-documented batches over large untraceable dumps.

## Scope disclaimer

Khasi has regional and social variation. This repository begins with a practical, transparent research baseline; it is not an official language authority or a substitute for Khasi speakers, educators or linguists.
