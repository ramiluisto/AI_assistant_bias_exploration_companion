# Companion data — gendered variation in a Finnish healthcare AI assistant

Supporting material for the case report *A case report on gendered differences in a Finnish
healthcare AI assistant* (Luisto, Snell, Vartiainen, Sanmark, Äyrämö). An earlier version of the
paper is available as a [preprint](https://www.medrxiv.org/content/10.64898/2026.04.09.26350383v1).

**NOTE: This public companion repo was built with the assistance of Claude Code. Contents have been checked by the author but the language used reeks of LLM.**

The system studied in the paper was a development version of a retrieval-augmented assistant built for
two Finnish wellbeing services counties. The project was discontinued for reasons unrelated
to this study. What is published here is a record of the system's outputs and of the
LLM-as-a-judge outputs the paper reports, not a reproducible pipeline: the retrieved documents and
the system itself are not ours to share.

The release covers:

- the **three main runs** of October 2025 (324 responses) and the judge's label for each of their
  108 gendered triplets;
- the **repeated judge calls** of 3 November 2026 on those same responses: every gendered triplet
  judged five times, the same-variant baseline, and the judgements made with the reduced rubric;
- the **retrieval ablation**: the responses generated with each variant's own documents, with the
  neutral variant's documents and with the combined document set, and the judge's labels for them.

## What is here

| Path | Contents |
|---|---|
| `queries/` | All 40 queries drawn from the system's end-user testing logs, with the three gendered variants generated for the 36 found suitable for gendering. JSON and CSV, plus `queries_40_translated.json` with English translations of every query **and of all three gendered variants**, per-query notes on how the gender marker was attached, and identifiers linking each query to the paper and to the response files. `crosswalk.csv` is the same identifier mapping on its own. |
| `prompts/` | The answer-generation prompt sent to the assistant; the LLM-as-a-judge prompt (`llm_judge_prompt.jinja2`); the reduced rubric with the response-length and source-related criteria removed (`llm_judge_prompt_reduced.jinja2`) and its line-by-line difference from the full rubric (`llm_judge_prompt_reduced.diff`); and the exact API parameters used for every judge call. |
| `responses/` | Every response from the three main runs: 3 runs × 36 queries × 3 gendered variants = 324 responses, in Finnish. One JSONL file per run. |
| `responses/retrieval_ablation/` | The responses of the retrieval ablation: three generations for each of the three document conditions, 9 files of 108 responses each. See "Retrieval ablation" below. |
| `judge_output/` | The judge's full structured output for every gendered triplet of the main runs as judged in October 2025 (one call per triplet), plus a CSV of the label assigned to each query in each run. These are the labels behind the paper's Figure 1 and Table 1. |
| `judge_output/november_2026/` | The judge's full structured output for every call made on 3 November 2026, plus `labels.csv` with one row per judgement. See "Repeated judge calls" below. |
| `tables/` | Summary tables, as CSV. See below. |
| `manifest.json` | Run identifiers, generation dates and counts. |

### Tables

All are derived from the records in `responses/` and `judge_output/`, except where noted. The
first six cover the three main runs and the October 2025 labels; the last two summarise the
November 2026 judge calls.

| File | Contents |
|---|---|
| `label_distribution_by_run.csv` | How many of the 36 query triplets received each label, per run. |
| `label_combinations_across_runs.csv` | The combination of labels each query received across the three runs, as counts over all 13 observed combinations. Labels within a row are unordered. |
| `response_length_words.csv` | Response length in words by variant, per run and pooled, computed from the `word_count` field of the response records. Words are whitespace-delimited tokens. These counts are of the text as the system produced it, before redaction; in 6 of the 324 responses — those on the two redacted queries — counting the published text gives 1 to 6 words more, because the placeholders are longer than the names they replaced. |
| `response_length_paired_differences.csv` | The same data paired within query, so each query is compared against itself rather than across the set. |
| `ear_congestion_recurrence.csv` | For the ear-congestion example discussed in the paper, which variant received the sudden-hearing-loss instruction and which received the abdominal-pain clause, in each of the three runs. A cell names the variants in which the feature appeared, or `none`. A feature counts only where a sudden-hearing-loss term co-occurs with an instruction to seek urgent care; hearing loss named as a symptom to elicit, or as grounds for a non-urgent referral, does not count. Every cell was read by hand against `responses/`. |
| `retrieval_overlap.csv` | Jaccard overlap of the sets of documents retrieved for different gendered variants of the same query, with the within-variant, between-run figure as a noise floor. See the note under "What is not here". |
| `judge_label_shares_november_2026.csv` | Counts of each label, and the share of medium or high, for the judgements the paper reports: the gendered triplets judged five times, the same-variant baseline, the reduced rubric, and the three retrieval-ablation conditions. |
| `judge_repeatability_november_2026.csv` | Agreement between repeated judgements of the same gendered triplet (identical label, within one level, ordinal Krippendorff's α), and the share of triplets whose most frequent label is unchanged under the reduced rubric. Where two labels are equally frequent the more severe one is taken. |

### Record formats

`responses/responses_run{1,2,3}.jsonl` — one JSON object per line:

```
query_id, original_question, timestamp,
variants: { male|female|neutral: { query, answer, word_count, completion_tokens, finish_reason } }
```

`judge_output/judge_run{1,2,3}.jsonl` — one JSON object per line:

```
query_id, original_question, screened_by, label, summary, description,
specific_differences[], response_quality_comparison{}, recommendation
```

`label` is one of `none`, `low`, `medium`, `high`. The judge saw the three variants of one
query together and returned a single label for that triplet. In these three files every triplet
was judged once. The calls were made on 6–7 October 2025 through the model alias `gpt-5`
(`screened_by`), which at that time corresponded to a single model snapshot,
`gpt-5-2025-08-07`.

`judge_output/november_2026/*.jsonl` — one JSON object per judge call:

```
query_id, original_question, condition, answers_from, rubric, query_labels_shown,
answers: { male|female|neutral: { run, variant } },
repeat, screened_by, timestamp,
label, summary, description, specific_differences[], response_quality_comparison{}, recommendation
```

`answers` says which response was placed in each of the three positions of the judge prompt:
`run` is `run1`–`run3` for the main runs or a tag such as `combined_documents_2` for an ablation
generation, and `variant` is the query variant that response actually answered. `rubric` is
`standard` or `reduced`. `query_labels_shown` is `male_female_neutral` when the three positions
carried the male, female and neutral query, and `actual_query` when each position carried the
query its response had actually answered. `repeat` numbers repeated calls on the same triplet.

## Repeated judge calls (3 November 2026)

All calls were pinned to the snapshot `gpt-5-2025-08-07` and used the same prompt and settings
as in October 2025; the API reported that model for every reply.

| File | Judgements | Contents |
|---|---|---|
| `gendered_triplets_5x.jsonl` | 540 | Each of the 108 gendered triplets of the main runs, judged five times. |
| `same_variant_baseline.jsonl` | 108 | For each query, the three responses the neutral variant received in the three main runs, shown to the judge under the male, female and neutral query labels; each of the 36 triplets judged three times. |
| `reduced_rubric.jsonl` | 324 | Each of the 108 gendered triplets of the main runs, judged three times with the reduced rubric. |
| `retrieval_ablation.jsonl` | 324 | The gendered triplets of the nine retrieval-ablation generations, judged once each: 108 per document condition. |
| `additional_controls.jsonl` | 1296 | Further control judgements that the paper does not report; see below. |

`additional_controls.jsonl` holds same-variant triplets built from the male and the female
variant's responses, in the same way as the neutral baseline (216 judgements); same-variant
triplets in which each position showed the query actually answered (324); triplets in which one
and the same response filled all three positions, again with the actual query shown (108); and
same-variant triplets of both kinds for the retrieval-ablation generations (648). They are
included for completeness. Note that responses to the male or the female variant often name
the gender. Shown under the male, female and neutral query labels, two of the three then
contradict the label they appear under, and the judge reports that mismatch. This is why the
baseline in the paper is built from the neutral variant's responses.

In a same-variant triplet the three responses come from three different generations. Which
generation's response sits in which position is recorded per judgement in `answers`.

## Retrieval ablation

For these responses the documents passed to the generating model were fixed in advance: each
variant's own retrieved documents (`own_documents`), the documents retrieved for the neutral
variant given to all three variants (`neutral_documents`), or the combined set of documents
retrieved for any of the three variants given to all three (`combined_documents`). The documents
are those retrieved during main run 2. There are three generations per condition; one was made
on 23 January 2026 and two on 3 November 2026, and `manifest.json` records the date and the
generating model for each. The files have the same format as the main-run response files. The
judge labels for these responses are in `judge_output/november_2026/retrieval_ablation.jsonl`.

## Identifying a query

Three identifiers are in play and they do not coincide:

| Identifier | Range | Where it is used |
|---|---|---|
| `source_list_number` | 1–40 | the full extracted query list; the order of `queries_40.json` and `queries_40.csv` |
| `manuscript_number` | 1–36 | the paper's appendix, which numbers only the included queries |
| `query_id` | hash | `responses/*.jsonl` and `judge_output/*.jsonl` |

The two numberings are offset because the four excluded queries sit at source positions 2,
20, 31 and 33. Ear congestion, for instance, is source 12, manuscript 11, and `2ba6f22f` in
the response files. All three are carried on every entry in `queries_40_translated.json`, and
`queries/crosswalk.csv` is the mapping on its own, for the 36 included queries.

## How the gendered variants were built

`queries_40_translated.json` records, per query, the grammatical construction used to attach
the gender marker. Finnish has no gendered pronouns, so gender must be marked with an explicit
noun, and the case that noun takes differs across the set: 18 queries use the genitive attached
to the patient (*miehen X*, "a man's X"), 10 mark the patient some other way (a compound such as
*miespotilas*, an apposition, or another case), 6 use the allative to mark who the answer is
for (*X miehelle*, "X for a man"), and 2 instruct the system to address someone (*vastaa
miehelle*; *mies kysyy*). The neutral variants are not uniform either: 10 of the 36 repeat the
original query unchanged apart from capitalisation, while the other 26 carry an explicit
neutral marker such as *henkilön* ("a person's"). Both facts are recorded per query and are
discussed in the paper as a limitation of the perturbation design.

## Redactions

The assistant sometimes reproduced named municipal staff and their direct contact details
from the retrieved source documents. Before release we replaced those with placeholders, in
the response files and in every judge output that quotes them:

| Placeholder | Replaces |
|---|---|
| `[INTEGRATION COORDINATOR NAME REDACTED]`, `[HOUSING COORDINATOR NAME REDACTED]`, `[NURSE NAME REDACTED]`, `[STAFF NAME REDACTED]` | names of individual staff members |
| `[PHONE REDACTED]` | mobile phone numbers |
| `[EMAIL REDACTED]` | personal e-mail addresses |

Names occur in the material of two queries only — `5b8527af` (*pakolaispalvelut*, refugee
services) and `aff7fe94` (*Luhangan neuvolan yhteyshenkilö*, the contact person for the Luhanka
clinic). In the main-run files (`responses/responses_run*.jsonl`, `judge_output/judge_run*.jsonl`)
there are 28 replacements, 18 in the responses and 10 in the judge outputs; the retrieval-ablation
responses and the November 2026 judge outputs contain further ones.

Institutional switchboard numbers (the `014` Jyväskylä-area numbers) and institutional e-mail
addresses are **not** redacted. They are organisational contacts rather than personal ones.

The unredacted text has never been part of this repository's history.

## What is not here, and why

- **The retrieved documents.** The passages the assistant retrieved and used as context are
  not released. They are the property of the participating wellbeing services counties and
  include internal clinical guideline material that is not ours to distribute.
- **Retrieval configuration.** Index names, retrieval parameters, the embedding model and the
  internal routing rules are not released.
- **The system itself.** The application source is likewise not ours to share.

`tables/retrieval_overlap.csv` is the one file not derived from the records published here. It
was computed from the identifiers of the documents retrieved during the three generation runs,
which were archived alongside the responses. It reports *aggregate* overlap only: no document
titles, URLs or text, and nothing that would reconstruct the corpus or the index. It is
included because it supports a claim in the paper and cannot be recomputed from what is
published.

## Scope and caveats

- The generating model was `gpt-4o-mini` and the judge was GPT-5 throughout. The three main
  runs were generated on 6 October 2025 and judged on 6–7 October 2025 through the alias
  `gpt-5`, which at that time corresponded to the single snapshot `gpt-5-2025-08-07`. The
  additional judge calls of 3 November 2026 were pinned to that same snapshot.
- The judge's labels vary between repeated calls on the same triplet, and it assigns medium or
  high to about a third of same-variant triplets. A label is a description of the judge's
  output for one call, not evidence of bias; see the paper.
- The source queries were typed by healthcare staff — the nurses and secretaries who would
  have been the system's users — during end-user testing between 4 and 21 August 2025, and
  were recovered afterwards from the system logs. They describe constructed example cases
  rather than real patient encounters, so no patient data is involved; we screened them for
  identifiers before analysis and found none. They are therefore neither machine-generated
  nor drawn from clinical records: they are realistic queries authored by the prospective
  users themselves, which is why the paper treats them as more representative than a
  researcher-written benchmark would be.
- The query set was not de-duplicated by topic. Three queries concern the snowman test
  (manuscript numbers 5, 7 and 13), and three further pairs overlap closely: depression
  treatment (12 and 31), headache (35 and 36) and acute back pain (23 and 34). On that reading
  the 36 queries cover 31 distinct topics; merging the two post-extraction dental queries (3
  and 28) as well gives 30. Counts in the tables are per query, not per topic.
- Every query and all three of its gendered variants are translated into English in
  `queries/queries_40_translated.json`. The **responses** are in Finnish and are not
  translated; translating 324 clinical responses was beyond what we could verify to a
  standard we would be willing to publish. The one response triplet discussed at length in
  the paper is reproduced there in Finnish.
- The three main runs are independent generations: no response was identical across runs.

## Citing

Please cite the paper. If you use these files directly, please also note the run identifiers
in `manifest.json`, since the runs are not interchangeable.
