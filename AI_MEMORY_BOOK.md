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
uv run --no-sync amb run --dataset precisionmembench --split single-turn --memory ai-memory-book-subject --name ai-memory-book-subject
uv run --no-sync amb run --dataset legalbench-rag --split mini --memory ai-memory-book-routed --name ai-memory-book-routed
```

The measured environment installed only the imports needed for these tracks, with versions constrained by the same lock. Unused Mem0 and Qdrant model imports were deferred locally. This PR leaves those providers untouched. Core and provider imports are lazy. AMB loaders, runner, modes and scorers were unchanged. The first tokenizer invocation can fetch the cl100k_base vocabulary. Download the complete dataset before offline replay.

## Configurations and limitations

- `ai-memory-book` uses native recall with 2,400 characters. It isolates users and keeps the first hit per document. It ignores metadata and has no tag support.
- `ai-memory-book-tagged` applies the caller's tag conditions to that prefix without backfill. It infers subjects and lifecycle labels from short notes. Only name tags allow approximate matching.
- `ai-memory-book-subject` adds aliases inferred from short leading headings. It can mistake descriptive words for names and miss relevant notes. On the 77 single-turn cases it passed 59, including 26/43 active cases. Precision was 0.7273 and recall 0.7220. The unfiltered baseline passed 17, with higher recall of 0.9468. This is the AMB port, independent of Tenure's separate evaluation.
- `ai-memory-book-knowledge` returns ranked original page spans with a token cap. It permits multiple hits per document. Character recall@5 was 0.214245 on the mini split.
- `ai-memory-book-routed` targets questions about a named document. FTS5 ranks documents using capitalized terms and numbers, falling back to all terms. It weights the opening 4,096 characters. Native recall then ranks pages in one document, and the adapter returns exact source windows under the shared token budget. It cannot combine multiple works in one response. On 714 neutral-name documents and 776 questions, character recall@5 was 0.448228 and character precision@5 was 0.0274. All returned windows matched their input documents. AMB's placement scorer strips whitespace and may map repeated passages to their first occurrence. We retained its 33,503 unplaced-character count.

These are public development and replication results. Earlier aggregate results and task formats were visible. The final short-note and document configurations were checked on synthetic examples before complete runs. All configurations use only supplied document text and caller inputs, with IDs used for addressing. No test assertions are exposed to the providers. No category, oracle or question limits were used. The legal corpus archive SHA-256 was `27431be37db9b1db23f8ab790a42d076adb1f72d7f9e7562e36a10573405f88d`. One incomplete native run was discarded after a disconnect. Timings reflect shared resources and local audit logging.

Results here are submitted for review. Website publication remains with the maintainers.
