# AI-Memory-Book retrieval

[AI-Memory-Book](https://github.com/Afloat16/AI-Memory-Book) is a local, source-addressed SQLite FTS5 archive. The providers use CPU lexical search. They need no embedding, answer or judge service. Each run creates private SQLite files, an ID map and raw retrieval logs under its own `_store`. Keep these files local. The two published-format result files use the ordinary AMB context and scoring fields.

## Reproduction

This evaluation uses AMB base `d0c47a0b5d84e06ffe4df0ebba1bee13d04c04b1` plus this provider registration. Use Python 3.12, SQLite with FTS5, a C compiler, and the pinned core below. From the AMB checkout run

```bash
git clone --filter=blob:none --sparse https://github.com/Afloat16/AI-Memory-Book ../ai-memory-book-core
git -C ../ai-memory-book-core sparse-checkout set src
git -C ../ai-memory-book-core checkout --detach 856775d4e0d7fde81fb7ccc922b9922dff2cdd7f
uv sync --frozen
CC=gcc MEMORY_BOOK_BUILD_NATIVE=1 uv pip install --no-deps -e ../ai-memory-book-core
export MEMORY_BOOK_TEXT_BACKEND=native
unset AMB_LEGALBENCH_NAMES AMB_PMB_RETURN_CAP
uv run --no-sync python -m unittest discover -s tests -p 'test_ai_memory_book*.py'
uv run --no-sync amb run --dataset precisionmembench --split single-turn --memory ai-memory-book-identity --name ai-memory-book-identity
uv run --no-sync amb run --dataset legalbench-rag --split mini --memory ai-memory-book-passage --name ai-memory-book-passage
```

The measured environment installed only the imports needed for these tracks, with versions constrained by the same lock. Unused Mem0 and Qdrant model imports were deferred locally. This PR leaves those providers untouched. Core and provider imports are lazy. AMB loaders, runner, modes and scorers were unchanged. The first tokenizer invocation can fetch the cl100k_base vocabulary. Download the complete dataset before offline replay.

## Configurations and limitations

- `ai-memory-book` uses native recall with 2,400 characters. It isolates users and keeps the first hit per document. It ignores metadata and has no tag support.
- `ai-memory-book-tagged` applies the caller's tag conditions to that prefix without backfill. It infers subjects and lifecycle labels from short notes. Only name tags allow approximate matching.
- `ai-memory-book-subject` adds aliases inferred from short leading headings. It can mistake descriptive words for names and miss relevant notes. On the 77 single-turn cases it passed 59, including 26/43 active cases. Precision was 0.7273 and recall 0.7220. The unfiltered baseline passed 17, with higher recall of 0.9468. This is the AMB port, independent of Tenure's separate evaluation.
- `ai-memory-book-knowledge` returns ranked original page spans with a token cap. It permits multiple hits per document. Character recall@5 was 0.214245 on the mini split.
- `ai-memory-book-routed` targets questions about a named document. FTS5 ranks documents using capitalized terms and numbers, falling back to all terms. It weights the opening 4,096 characters. Native recall then ranks pages in one document, and the adapter returns exact source windows under the shared token budget. It cannot combine multiple works in one response. On 714 neutral-name documents and 776 questions, character recall@5 was 0.448228 and character precision@5 was 0.0274. All returned windows matched their input documents. AMB's placement scorer strips whitespace and may map repeated passages to their first occurrence. We retained its 33,503 unplaced-character count.

- `ai-memory-book-identity` resolves the caller's name candidates against aliases inferred from each eligible user's short note headers. Explicit tags take precedence. Numbered objects and compound relation names are kept together, and fuzzy lookups can use a restricted single edit. The resolved terms feed native recall with an internal prefix budget of 8,192 characters, up from 2,400. The caller's k still applies before filtering. On the AMB single-turn port this passed 77/77, including 43/43 active, 25/25 structural and 9/9 trivially empty. Four blank queries were handled directly by the harness. Precision and recall were both 1.0 across 43 defined values. The heuristic can miss aliases and misread ordinary sentences. Of 24 separate synthetic development lookups it matched 23 exactly.
- `ai-memory-book-passage` splits a named source from a question at a semicolon, ranks works with FTS5 and retrieves the stored source session. Within that source, a local lexical ranker uses weighted term and phrase matches, an English business glossary, spelling similarity and definition syntax. It returns a whole short source or up to five disjoint contiguous source windows. This ranker replaces native page ordering. It still cannot recover from selecting the wrong source. The full mini run returned 2,824 excerpts across 776 questions. Character recall@5 was 0.784196 and precision@5 was 0.0408. The maximum joined content was 4,096 cl100k_base tokens. The upstream locator reported 47,124 unplaced characters, including whitespace normalization. Every excerpt was verified against its original source.

## Selection and disclosure

The two published-format files in this revision replace [the earlier pair](https://github.com/Afloat16/agent-memory-benchmark/tree/3fba26f11451e7f27c9864249523dccaef34c2ac). These were **public development runs**. We inspected public queries, note formats and failure patterns and iterated on the same tasks. The intermediate short-note variants passed 62, 71 and 75 cases. Earlier passage prototypes used the existing directory and public scorer before a fresh complete run. These scores cannot establish blind generalization. The providers use document text and caller inputs. They do not consult reference answers, evaluation labels, external IDs as search terms or question-specific exceptions. No category, oracle or question limits were used. The legal corpus archive SHA-256 was `27431be37db9b1db23f8ab790a42d076adb1f72d7f9e7562e36a10573405f88d`. One partial run of the older native baseline was discarded. Timings reflect shared resources and local audit logging.

Results are submitted for review. Website publication remains with the maintainers.
