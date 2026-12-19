# Khasi language data resources and acquisition plan

Last reviewed: 2026-12-19

## Why this inventory exists

KhasiGPT needs examples of real Khasi usage, not only general research notes. The resources below can support vocabulary, grammar, translation and evaluation, but they have different content types, coverage, quality and reuse conditions. A large dataset is not automatically a suitable or legally reusable conversational training set.

## Resources identified

### 1. Tham Khasi annotated corpus

- Catalogue: https://www.islrn.org/resources/926-738-235-188-8/
- Reported size: 4,386 sentences, 83,312 words, 5,465 word types and 94,651 tokens including punctuation.
- Content: Khasi sentences extracted from prescribed textbooks for secondary through postgraduate education (2015–2016).
- Annotation: manual part-of-speech tagging using the BIS tagset.
- Best use: formal/educational syntax research, POS examples and language-analysis evaluation.
- Limitation: textbook language is not a substitute for casual conversation. Confirm ELRA/rightsholder access and reuse terms before importing.

### 2. Project BoLI Khasi resources

- Resource catalogue: https://boli.unreal-tece.co.in/resources
- Dataset showcase: https://life.unreal-tece.co.in/showcase/boli-khasi-translation
- Public preview describes speech recordings, transcriptions in IPA and native scripts, English translations and speaker metadata.
- The broader research dataset describes at least 1,000 carefully selected translation sentences designed to cover grammatical and morphosyntactic structures.
- Best use: high-value native-speaker translation examples, speech/transcription research and evaluation across grammatical constructions.
- Governance: the public preview is identified as CC BY-NC-SA 4.0. The full research dataset has separate access conditions and must not be assumed to share the preview licence. Project materials describe contributor co-ownership and consent requirements. Request permission for the intended use before copying, indexing or deploying data.

### 3. Khasi monolingual dataset on India Data

- Record: https://india-data.org/dataset-details/7ecb9ccc-5033-4863-8283-241218e2e0c5
- Reported size: over 203,000 sentences and approximately 15 million tokens.
- Description: text compiled from permitted online news sources, split into training, validation and test sets.
- Best use: lexical/domain coverage, corpus analysis and possible language-model research after rights review.
- Limitation: news text is not conversational speech. Read the dataset user agreement and inspect underlying source terms before use, especially for commercial deployment.

### 4. Bapyn English–Khasi parallel corpus

- Dataset card: https://huggingface.co/datasets/Bapynshngain/Bapyn-En-Kha
- Reported size: 70,065 aligned English–Khasi sentence pairs.
- Reported licence: CC BY-NC 4.0 on the dataset card.
- Best use: translation examples and evaluation, after verifying exact version and provenance.
- Limitations: access requires accepting a contact-information condition. The non-commercial licence does not authorize unrestricted commercial deployment. Do not copy into production without confirming terms.

### 5. Arunodaya quadrilingual pilot dictionary

- Project announcement: https://www.arts.chula.ac.th/chulaseal/2024/03/05/arunodaya-quadrilingual-dictionary-of-khasi-hindi-english-and-thai-officially-launched/
- Reported size: approximately 3,000 Khasi–Hindi–English–Thai entries.
- Best use: lexical lookup and sense comparison.
- Limitation: described as a pilot with possible imperfections. Seek data access and reuse permission; do not scrape or bulk-copy entries.

### 6. KhasiDRP and Bharatavani

- KhasiDRP: https://udaycruise2903.github.io/khasidrp/
- Bharatavani Khasi dictionaries: https://sec.bharatavani.in/khasi/dictionaries
- Best use: discovery of Khasi–Khasi definitions, learner vocabulary and dictionary references.
- Limitation: inspect the underlying edition, editorial process, completeness and item-level rights before importing.

## Acquisition priorities for KhasiGPT

1. Contact Project BoLI about research access and a licence that explicitly covers the intended deployment, storage, retrieval and model use. Its native-speaker-reviewed translation material is especially valuable.
2. Contact the Tham Khasi corpus/ELRA rightsholder for access and permitted NLP uses.
3. Review the India Data user agreement and source terms for the 203K-sentence monolingual dataset.
4. Review the exact licence and gated-access terms for the Bapyn parallel corpus. Do not use a non-commercial corpus in a commercial service without separate permission.
5. Request Arunodaya dictionary data access and reuse terms.
6. Build a small consented conversational corpus with Khasi speakers, with variety, register, speaker consent, reviewer and provenance metadata.
7. Create a native-speaker-reviewed gold test set for everyday conversation, translation, grammar, politeness and regional variation.

## Import and review rules

- Store only records whose intended use is explicitly permitted.
- Preserve source text exactly; keep normalized search forms separate.
- Store source URL, licence, access conditions, contributor/consent metadata, language variety, register and review status.
- Distinguish formal written Khasi from everyday conversational Khasi.
- Never treat machine-generated translations or unreviewed scraped text as verified Khasi.
- Keep train, development and test splits separate. Do not leak test examples into prompt context or training data.
- Give native speakers and contributors attribution and control consistent with the applicable licence and consent.
