# Rebuild handoff

Continue on `main` in the existing checkout. Preserve concurrent work. Contributor/review rules
live in [AGENTS.md](../../AGENTS.md); this page records where to resume, not a second contract.

## Resume here

Active grill-me workstream (sequential mode, existing checkout on `main`):
[benchmark baseline](../brainstorms/2026-10-12-benchmark-baseline.md). Questions live per area in
[questions](questions/README.md). The ingress/cache session ended 2026-10-12; its capture is
historical. To resume on any machine: pull `main`, read this section, the capture's latest round
and the question files; then check `git log` against the state below.

- **P16 implemented (2026-11-11):** [store-managed text search](../specs/text-search.md),
  approved by the owner (“go ahead P16”). Memory/generic SQLAlchemy reuse BM25 snapshots;
  SQLite has persistent FTS5 snapshots, explicit atomic rebuild/read transactions and settings
  checks. 624 tests passed, including 65 text-search cases; ty, Ruff, Cargo and strict MkDocs
  passed. 18 of the same generic cases passed locally on PostgreSQL 18.6. Fixture
  FTS5 R@2/R@5 0.550/0.750 versus reference 0.600/0.775 meets the approved tolerance.
  Review defects fixed: settings/MATCH race, unresolved constructor annotations, custom NUL
  query terms; tokenizer behavior tests strengthened. Claude host peer auth failed (revoked
  OAuth); independent GPT-family fallback used (exact model unavailable). Full dispositions
  are in the spec. Implementation commit `3b2ba83` is pushed;
  [CI](https://github.com/fkarg/triplum/actions/runs/43051187809) and
  [Docs build/deploy](https://github.com/fkarg/triplum/actions/runs/43051187813) passed.
- **Awaiting owner (2026-11-27):** approval of the P17 `Embedder` draft (DF1 answered: paired
  query/passage methods; [spec](../specs/embedding.md)), DF4/DF5
  ([questions](questions/dense-fusion.md)), and scope of the requested showcase rebuild with
  local LM Studio/Ollama models ([capture](../brainstorms/2026-10-12-benchmark-baseline.md)).
  Showcase path proposed: P17 → one OpenAI-compatible local embedder adapter → DF2 vector index →
  DF3 fusion → LQ1 LLM protocol and closed-book/BM25/oracle QA → example with metrics table.
  Run identity (BE6) and native Postgres extensions remain open. Richer persona examples remain
  queued; the Viewer concept page waits until Viewers return.
- **Mutation-track items that touch this topic** (from [the pilot](mutation-pilot.md)): P13/P14
  survivors (`RetrievalHit` `frozen`, `==` → `is` on collection ids because tests pass the same
  UUID object, keyword-only `sources()` parameters, `@abstractmethod` on `sources()`), a
  parametrized frozen-records test, non-SQLite URL pool settings, `close()` pseudo-tested on
  `SQLiteBackend` and `SQLAlchemyStore`. P16 pins value-equal reconstructed UUID collection scope and verifies non-SQLite behavior
  against real Postgres; remaining mutation-only coverage stays queued for a scoped test-quality slice.
- **Not in this repo:** an uncommitted edit to the owner's global agent instructions
  (`~/configs/coding-agents/configs/shared/AGENTS.md`, on the machine "margo": do not mention
  omitting the co-author trailer); the owner commits that repository.
- **Done (2026-11-08):** persona documentation wave (two rounds,
  [run report](../personae/runs/2026-11-08-persona-wave.md)); P13 strict records and P14
  collection-scoped `sources()`/BM25 implemented ([spec](../specs/retrieval.md)). RT9 answered
  (keep). **Current topic: storage, indexing and retrieval building blocks** (owner, 2026-11-08). Policies
  recorded (AGENTS.md, capture): collections are corpus boundaries, never access; the store is the
  source of truth; Viewers deferred; explicit building blocks over interfaces for their own sake.
  RT10 folds into this topic (owner leaning: indexes store-managed; Retriever's value open).
  ST1-ST5 answered by the owner ([storage questions](questions/storage.md)). P15 optional Viewer
  implemented. P16 is implemented; the completion checkpoint above is current.
  `uv sync --group mutation` is required for typing the mutation scripts and now runs in CI.
- **Done (2026-11-08, jolly):** P10 mutation pilot ([record](mutation-pilot.md)):
  `scripts/mutation.py`, full pass and diff-scoped run, survivor review; tests for top gaps 1–4
  added, each verified against its mutant; full kill-matrix pass analysed ([record](mutation-pilot.md);
  raw results only on jolly). **Next on this track:** read more of the 54 low-checking tests and the
  record's remaining queue; store/record gaps wait for the storage topic. Interface work after storage: IRCOT preset with
  stemming, dense retrieval/fusion (DF) or the LLM protocol (LQ1) for closed-book/oracle baselines.
- **Implemented this workstream:** P8 BM25 retriever and P9 recall scorers
  ([spec](../specs/retrieval.md)), first BM25 R@2/R@5 example, character recall (BE21), HotpotQA reference dataset with download
  on first use into the shared cache folder, `triplum datasets` commands and catalogue-generated
  licence rows ([contract](../specs/cli-selection.md#dataset-utilities)); P6 `Source.external_id` and P7 Viewer, store-owned access and
  Viewer-taking reads ([spec](../specs/source-access.md)); P5 benchmark inputs ([spec](../specs/benchmark.md)): QA
  records, `QABenchmark`, `LegacyFixture`; deterministic UUIDv8 Source/Chunk ids, `collection_id`, chunk
  ordinals, frozen records ([record types](../specs/record-types.md)); insert-only sources and
  `replace_chunks` with one current chunk list per source; `SQLAlchemyStore.close()`.
- **Open but deferred** (documented, revisit later): Q13–Q17, Q28–Q33 ingestion items, BE10,
  BE11, BE13–BE17, DF2–DF3, LQ1–LQ2. DF1 is the current prepared owner round.
- No background agents or uncommitted work at handoff. Peer-review JSON is saved per machine; the
  review IDs in docs are retrievable with `peer-review --show` only on the machine that ran them, so
  the docs record each review's dispositions in full.

Earlier work resolved Q4 with a bounded referenced-class identity improvement. The wider
library audit against the owner-maintained [goals](../goals.md) remains the context for the
remaining decisions.

- Working agreement: slow, step by step, with owner review. Do what follows directly from the goals
  and instructions; put everything else to the owner as questions.
- Next: resume remaining
  record/interface questions in [open questions](questions/ingress-identity.md), one decision at a time. The owner
  deferred Q7's exact span counting/partial-credit choices until benchmark design. Earlier peer
  summaries for Q7 and Q9–Q12 are recorded there (review `4e752214c2144f13b6021c9dcbb48679`);
  its saved full response is unavailable on this machine.
- Q4: the owner accepts bounded inference for quick experimentation. Static discovery now tries
  existing loaded-definition hashing for referenced application classes, falling back to their
  qualified names when unsupported. Traced references, external classes and Pydantic model
  contracts retain their limits. No Python hash or class fingerprint hook is invoked.
  [Implementation and review](referenced-class-identity.md) record the slice. Verification:
  257 tests passed with 89% branch-inclusive coverage; typing, Ruff, Cargo checks/tests and strict
  MkDocs passed. The new class-helper guide example and existing cache reuse example ran.
  Existing SQL connection-cleanup warnings remain. No push or remote CI run was requested.
- Earlier audit fixes: `Chunk.origin` is a plain string; `MarkdownFolder` fingerprints cover
  absolute paths; the CLI reports inexact selector matches and handles `--name` on an empty
  cache; static identity rejects globals that are both assigned and read, and function-local
  imports of application code. Cache docs now have an Advanced section.
- Known: unsupported class definitions and output-model contracts can still require clearing
  affected cache entries. Source/Chunk methods satisfy the cache protocol, but their fingerprints
  omit IDs/bindings; arbitrary bound-record caching still needs complete effective inputs (Q9–Q11).
- Command-line scope is recorded in [the CLI contract](../specs/cli-selection.md).

## Background: identity and fingerprinting audit

The current task is an interface/concept audit, starting with identity and fingerprinting.
The owner authorized automatic configured-computation identity from code, selected configuration
and statically resolved application helpers, without manual dependency declarations or version labels.
[Identity interfaces](../specs/identity-interfaces.md) records that contract and its review.
`FingerprintedComputationMixin` and `CachedStep` now use explicit configuration hooks; value projections remain
independent of creation history and computation definitions. The owner also authorized the
[data-model base](../specs/data-model-fingerprints.md): `FingerprintedDataModel` supplies field-value
identity for use with bare decorators, with explicit exclusions and custom projections.
`FingerprintedDataModelMixin` supplies the same data identity to existing Pydantic bases;
`FingerprintedComputationMixin` names the separate computation helper.
Automatic helper discovery uses the shared loaded-definition engine; decorators refresh its bounded
projection before each lookup, permitting helpers defined later in a module. Optional `dependency_mode="traced"`
refreshes root identity and validates manifests before reuse; tracing records supported application
calls on misses. Unknown dependencies decline admission rather than forcing cached children to
rerun. See [computation dependencies](../specs/automatic-helper-identity.md) for its approved
design and the bounded static inference guarantees.
Record identity migration and further interfaces remain outside this approval.

## Completed identity and tracing slice

Implementation and documentation are committed; no tracing implementation task remains pending.
Resume with the owner's next interface question rather than expanding dependency inference or
migrating record identities automatically.

- `64da08d`: completed computation naming and the separate data mixin/Pydantic model base.
- `213d800`: automatic bounded static helper discovery, without manual dependency lists.
- `d29105c`: optional runtime tracing for `@cached`, `@cache.cached` and `CachedStep`.
- `1ba69ce`: production cache benchmark, raw measurements and performance report.
- Concurrent session's `4b53547`: function-name/source metadata and name-based cache clearing;
  this work is integrated and preserved.

Static mode remains the default; P3 refreshes its bounded inferred function identity each lookup. Traced mode
refreshes root identity, records application calls on misses and validates dependency manifests
on hits. A small input-addressed manifest index selects separately stored result blobs, preserving
A→B→A reuse. Index and result tables carry the same function metadata for name-based clearing.
Unsupported inference computes without admission; a static child cache hit is retained and
prevents parent admission rather than being rerun. Unknown receivers, ambiguous aliases,
semantic mutation, external memoization and nested configured computations have conservative
limits. Other-thread activity can prevent admission. Native code, files and external services
are not automatically covered. See the [tracing guide](../infrastructure/cache/tracing.md).

Claude Opus 5.5 review `f13e7f0d5d1342fa91f2517db0db1601` found unique stale-hit defects involving
receiver class constants, semantic mutation and equal code objects with different globals;
these changed the implementation and have regressions. Follow-up probes added closure-binding
identity, cross-helper mutation checks and empty-closure-cell coverage. Full review dispositions
remain in the [dependency spec](../specs/automatic-helper-identity.md#independent-reviews).

Verification at completion: 238 tests passed with 89% branch-inclusive coverage; typing, Ruff,
formatting, strict MkDocs and staged pre-commit checks passed. All 19 teaching examples ran
successfully with empty and populated caches. Rust checks/tests passed during this slice; Rust
was unchanged. Existing SQL connection-cleanup warnings remain. The hook's newer `uvx ty`
required `Generator[None]` return annotations for context managers; that correction is committed.
No push or remote CI run was requested.

[Measurements](tracing-performance.md): traced hits cost 0.66–1.23 ms, versus 39–72 µs for static
hits in the measured workloads. The larger computation improved from 4.085 ms uncached to
0.659 ms traced; tiny operations remain faster to recompute. Raw samples include source hashes
and environment details; they precede only the annotation correction above. These are local
microbenchmarks, not evidence of tens/hundreds-of-GB backend scaling. Further optimization and
competing-backend comparisons remain future work.

## Existing cache and record checkpoint

The dirty-serving API-link regression is fixed in `18c29ca`: the hook restores skipped module
object references from the previous inventory while retaining changed-module-only rendering.

The owner authorized the optional computation cache and a small reuse example for review.
`triplum.cache` and `examples/cached_pipeline.py` are the first implementation. Read:

- [Cache interfaces](../specs/cache-interfaces.md) for declarations, guarantees and peer reviews.
- [Automatic helper implementation](automatic-helper-identity.md) for the current slice.
- [Initial implementation plan](cache-implementation.md#progress-and-rulings) for progress and verification.
- [Earlier identity/cache analysis](../specs/cached-pipeline.md) for research and tradeoffs.

Convenience defaults (`@cached`, `@cache.cached`) are implemented; see the
[cache guide](../infrastructure/cache.md) for usage and the implementation plan for review status.

The owner selected per-computation SQLite tables with input-only row keys and removed codec
format identity/migrations. Incompatible output contracts require representing their changed
definition in process identity or clearing; there is no manually maintained version counter.
`triplum cache stats` and `cache clear` are implemented; stats scans counts only with `--details`.
Both support `--name` to select recorded function names across computation fingerprints.
The cache guide and interface spec record lifecycle guarantees and peer dissent.

Source/Chunk deterministic UUIDv8 identity, `collection_id` and chunk ordinals are implemented;
[Record types](../specs/record-types.md#decisions) is authoritative, including what remains open.

## Other implementation boundaries

The [overview](../flow.md#implemented-foundations) and linked guides describe the current modules.
Collection's baseline was added in `7a2858f`; membership/store operations remain deferred.
`steps/indexing.py`, `steps/ingestion.py`, `examples/naive.py` and their tests are owner prototypes
under review. Generated API presence does not establish approval.

## Known issues and deferred work

- Reconstructed records get fresh IDs; rerun insertion semantics remain open.
- `RecordDataset.fingerprint()` includes record IDs. Dataset semantics and the owner's interest
  in lazy fingerprints available after consumption need review.
- Replacing a source retains its old chunks and can break their text correspondence. Replace-by-ID
  and reads without a Viewer do not satisfy history/access requirements.
- `utils.data.Source` is a dataset type alias that clashes with `datatype.Source`.
- Revisit the proposed `(source_id, start)` index after ordinal and result-membership decisions.
- `SQLAlchemyStore.sources()` loads everything; row-by-row merging is slow.
- Manual documentation examples are not automatically tested. The Collection guide needs a
  later improvement pass, deferred by the owner.
- SQL store tests have emitted connection-cleanup warnings. Use current check output, not old
  handoff test counts, to establish verification status.

Remaining record reviews cover representations/vector configuration, mentions/entities/relations,
groups/summaries and processing results. Benchmark cache methodology is deferred; do not add
bookkeeping timestamps to fingerprints to force recomputation.
