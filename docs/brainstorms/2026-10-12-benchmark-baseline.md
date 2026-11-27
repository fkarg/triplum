# Benchmark baseline workstream

## Goal and scope

Owner request (2026-10-12): grill-me on the highest-value design areas, in priority order:

1. Benchmark inputs, gold evidence and measurement contract (`BE`).
2. Retrieval result type, Viewer-aware read contract and BM25 baseline (`RT`).
3. LLM protocol and minimal closed-book / BM25 / oracle QA workflow (`LQ`).
4. Dense retrieval and fusion as controlled substitutions (`DF`).
5. Cache binding designed against one real expensive block: continues as Q10/Q11 (+ needed
   slices of Q12/Q14/Q17) in [open questions](../plans/questions/ingress-identity.md), owned by the
   concurrent [ingress and caching](2026-10-12-ingress-caching.md) workstream.

Ranking source: read-only review this session; independent peer gpt-6.1-sol (codex),
review `c95f8ffc076943339ba3e42fc43d14ca`, produced the same ordering. Peer added two
verifications: confirm gold-to-span recoverability first; prove benchmark-wide cache bypass
across nested decorated calls.

## Execution and checkout

- Mode: sequential (default). Concurrent mode not offered yet.
- Checkout: existing checkout on `main`, no worktrees or branch switches (AGENTS.md rebuild gate;
  global CLAUDE.md default). A concurrent session works on ingress/cache; preserve its edits and
  that session ended 2026-10-13 with its work committed (`472b3a4`, `be042db`, `603921e`).
- Review gate: each interface goes through declaration draft → Claude Opus / cross-model peer →
  owner approval before implementation (AGENTS.md).

## Owner policies

- **Easy generic path plus override points** (owner, 2026-11-08; scope: storage, indexing,
  querying and later stages): always offer a generic common path (e.g. SQLAlchemy-level defaults)
  and ways to override parts where quality, benchmark or performance reasons justify it;
  specialized versions for popular backends are chosen by popularity vs specialization cost vs
  performance gain. Keep reference implementations even when they do not map cleanly.

- **Collections are corpus boundaries, not access; the store is the source of truth for records
  (later permissions)** (owner, 2026-11-08; scope: all storage, retrieval and evaluation design).
  Recorded in AGENTS.md. Resolves: Collection never moves into Viewer (RT10 option E dropped).

- **Viewers deferred** (owner, 2026-11-08): focus on storage, retrieval and evaluation pipelines
  first; Viewer design (construction viewer, per-viewer statistics, concept page) returns later.
  Existing rule stands: reads take a Viewer.

- **Explicit building blocks over interfaces for their own sake** (owner, 2026-11-08; scope:
  storage/indexing/retrieval design): indexing and retrieval are tied to the storage backend and
  its optimization targets; do not abstract across backends where it is lossy. Owner leaning:
  indexes store-managed; the value of a backend-independent Retriever is open.

- **Mutation coverage measures test quality; do not wait on CI** (owner, 2026-11-08; scope: all
  testing work). Line/branch coverage is only a zero-coverage indicator; Google-style mutant
  rules apply; checks stay local and non-blocking. Details: [testing questions](../plans/questions/testing.md).

- **Provided datasets live in the triplum cache and download on first use** (owner, 2026-11-07;
  scope: built-in datasets, likely model weights per the CLI contract). Applied: `cache_home()`
  shared with the computation cache; `HotpotQA()` and `MultiHopRAGCorpus()` fetch when missing.
  Dataset CLI management (list, download ahead, verify, remove, licence) still needs its contract;
  round 9 answers in [datasets questions](../plans/questions/datasets.md).

- **Simpler version now, full privacy suite eventually** (owner, round 8 RT7, 2026-11-07; scope:
  access and privacy features): ship the simplest correct access behaviour, document its
  tradeoffs, extend later. Resolves: RT7 (c), no visibility memo.

- **One Q&A file per design area** (owner, 2026-10-12, this request). Implemented as
  `docs/plans/questions/` with area prefixes. Scope: all design questions going forward. The
  existing `open-questions.md` stays the ingress/cache file until its concurrent session allows a
  migration; Q7 (gold evidence) is cross-referenced from `BE`, not moved, for the same reason.
  AGENTS.md still names the single file; updating it is proposed, not done.

- **Evaluation choices are configurable options** (owner, round 1 answers to BE3/BE5, scope: all
  evaluation/measurement: recall counting, answer normalization/matching, evidence scoring).
  Define the interface first; commonly used academic variants must be available; research how
  papers measure before defining anything of our own, so results stay comparable. Resolves:
  BE5 is a pluggable policy, not one chosen rule; BE3 counting is a parameter with a default.
- **Provenance is fundamental** (owner, goals.md commit `8a3d81f`, reaffirmed in round 1): every
  search result traces to its source span; each source carries provenance to the original document;
  needed for answer trust, automatic verification and evaluation.

- **Lists, not variable-length tuples, in record fields** (owner, round 2 BE1). Scope: record and
  interface declarations. Fixed-arity pairs (e.g. a span) are not covered; ask if unclear.
- **Constraints before component shapes** (owner, round 2 BE10): identify the surrounding lifecycle
  and the full set of interfaces before fixing an individual interface's shape. Eval is likely a
  hierarchical pipeline of steps (normalisation etc. as blocks within it). Resolves: BE10 is
  reopened and waits for the lifecycle/interface map (BE14).
- **Block catalogue documentation** (owner, round 2): once interfaces are settled, write text-heavy
  docs: one overview page of all interfaces/steps, one page per interface with its implementations
  and usage, including cache examples for the more expensive steps. Target for a later P task; not
  before the interfaces it documents are approved.

- **Established baselines as configurable presets** (owner, round 6 Q5, 2026-11-04; scope: all
  baselines and techniques): ship the established published configurations as named options and
  keep every parameter tunable. Resolves: RT4 is a preset set (default IRCoT/ES-like), not one
  pinned setting.

- **Resumable from any machine** (owner, 2026-11-04; scope: all triplum sessions, standing): commit
  and push `main` before ending any state-changing turn; handoff and capture carry everything
  needed to resume. Recorded in AGENTS.md (Verification and workflow).

## Architecture summary (current state)

No QA dataset type, retrieval result, text/vector index, Viewer, LLM protocol, answerer, metrics or
run loop exist. Corpus datasets (MultiHop-RAG, FRAMES, MarkdownFolder) yield `Source`.
`tests/fixtures/hotpotqa.json` has 234 documents and 20 questions; its 40 gold references are old
integer chunk ids that match no document id.

## Settled decisions (inherited)

- Q7 (owner): gold evidence is span-based; full or mostly-full span coverage wanted; proportional
  partial credit possible; exact counting deferred until benchmark design (now).
- Goals: benchmark runs neither read nor write the cache; seeded stochastic repeats; judge from a
  different model family than any reader; required metrics EM, F1, Contain-Acc, Judge-Acc, R@2,
  R@5, indexing cost; baselines closed-book, BM25, dense, fusion, oracle, non-LLM extractor.
- AGENTS.md: corpus and optional QA/extraction inputs compose separately; no universal
  benchmark-task schema; built-in datasets live in `datasets/`.

## Backlog

| ID | Decision | Prerequisites | Status |
| --- | --- | --- | --- |
| BE1 | QA benchmark dataset interface | — | Answered round 6 (mixed) |
| BE2 | How gold identifies its document | ID state report (done); Q12 status | Re-present with ID facts |
| BE3 | Evidence recall | — | Answered round 2 |
| BE4 | Gold granularity | — | Answered: native granularity, recorded |
| BE5 | Answer normalization and containment | — | Answered by policy: pluggable, academic variants |
| BE10 | Answer-scoring interface | BE14 | Reopened |
| BE11 | Per-question context (distractor) settings | BE14, collections | Deferred by owner |
| BE14 | Benchmark run lifecycle and full interface map | — | Accepted as frame (gap → BE17) |
| Q22, Q23, Q9 | Source id, collection, fingerprints | — | Answered round 4 |
| Q24, Q25 | Chunking result membership; store writes | — | Re-present with context |
| BE17 | Persistence between stages; separate index-build and retrieval runs | BE16, Q22–Q25 | Ready later |
| RT1 | Retrieval hit record | BE14 | Answered round 7 |
| RT2 | Retriever and oracle selector | BE14 | Answered round 7 |
| BE15 | Evaluation layering | BE14 | Round 3 |
| BE16 | Sample/run records, usage, errors | BE14 | Round 3 |
| RT3 | Viewer contract; where access lives | — | Answered round 7 |
| LQ1 | LLM request/response protocol | BE16 | Queued |
| RT4 | Evidence formatting and citation format | LQ1 | Queued |
| BE12 | Retrieval-metric interface | RT1 | Answered round 8 (b) |
| BE13 | Multi-session / episodic benchmarks (LongMemEval) | BE1 | Deferred |
| BE6 | Run identity record and benchmark-wide cache bypass | BE1, LQ protocol | Backlog |
| BE7 | Unanswerable / no-gold handling and eligibility reporting | BE1, BE3 | Backlog |
| BE8 | Oracle-passage baseline construction | BE2, BE4 | Backlog |
| BE9 | Judge protocol (prompt, binary, validation sample) | LQ protocol | Backlog |
| BE18 | Evidence key → Source resolution | — | Answered round 7 (external_id) |
| BE19 | Revisions of one document vs unique external_id | BE18, history | Flagged |
| RT5 | BM25 default preset | — | Answered round 8 (HIPPORAG1) |
| RT7 | BM25 index corpus, masking, statistics scope | RT3, RT6 | Answered round 8 (c) |
| RT8 | Tokenizer ownership and preset fidelity | RT5 | Answered round 8 |
| BE21 | Gold character-coverage proportion alongside strict span recall | BE12 | Answered: added (CR@k) |
| RT6 | Store read/write semantics under a Viewer | — | Answered round 7 (raise) |
| new | Source provenance to the original document (goals edit) | ingress area | Candidate, to raise with concurrent session's Q series or here |

## Investigations

- Local fixtures/history/datasets map (explore subagent, read-only; facts checked by script):
  - All fixtures share one shape: `questions` (id, question, answer, aliases, gold: list[int],
    qtype, answerable, as_of, metadata), `documents` (id, source, text, segments, uri,
    observed_at, grants, metadata), optional `triples`. 16 corpus+QA fixtures; 10 question-only
    (gold empty); 7 extraction-only.
  - **Old gold ids are fully recoverable**: `chunk_id(doc_id, ordinal)` = first 15 hex of
    sha256("chunk\0" + canonical_json([doc_id, ordinal])) (`cad9ea4^:src/triplum/data/corpus.py:27`).
    Every gold id in all 16 corpus+QA fixtures resolves to (document id, segment) → paragraph-level
    (document, [start, end)). Fact-level spans recoverable as verbatim substrings for multihoprag
    (44/44), ectqa (55/55), qasper (226/233); hotpotqa_full supporting-sentence titles all match.
  - Old design (deleted `cad9ea4`, `477e9d0`, `eff578c`): frozen Question record; GoldMappingError
    instead of silently empty gold; HotpotQA-normalised EM/F1 max over aliases; contain = normalised
    gold substring of prediction; recall = fraction of gold ids in top-k, None without gold; binary
    judge `{correct: bool}` with enforced different family; `LLM.complete(messages, schema, params)`
    keyed by request hash; run identity fields incl. corpus/questions hashes, config, models, prompt
    hashes, seed, replicate, viewer; Viewer = principals, as_of_valid, as_of_recorded,
    permission_revision.
  - Current: `MultiHopRAGCorpus` loads corpus only; `datasets/frames.py` is a Polars frame stream,
    not the FRAMES benchmark. No QA/evidence/metric/retrieval/Viewer/LLM types. `make_fixture.py`
    is gone; `datasets/manifest.json` is unreferenced.
- External research (web subagent, cited): HotpotQA/2Wiki sentence-level supporting facts,
  MuSiQue paragraph `is_supporting`, MultiHop-RAG (title, url, fact) with whitespace-stripped
  substring relevance, FRAMES page URLs only. HippoRAG R@k = passage-set intersection with
  passage = retrieval unit, plus AR@k; KILT counts complete provenance sets and lost ~18% of
  examples re-anchoring spans across Wikipedia versions; Chroma uses token recall/IoU; RAGChecker
  notes chunking bounds recall. SQuAD normalization + max over aliases; HotpotQA yes/no rule;
  Contain-Acc in FlashRAG/Adaptive-RAG/Self-RAG is character substring ("no" matches "not").
  FRAMES autorater κ 0.889 vs humans; self-preference bias supports cross-family judges. Run
  identity practice: Inspect EvalSpec, lm-eval git/doc/prompt hashes, HELM per-request state;
  hosted seeds are best-effort, so harnesses log requests rather than claim reproduction.
- Owner edited goals.md during this session (uncommitted): user-specified corpora should be as
  straightforward as public benchmarks; **provenance is fundamental**: every search result traces
  to its source span, and each source carries provenance to the original document. Affects BE2,
  BE4 and the RT area; raises a Source-provenance question for the ingress area.

- Recall/citation/matching research (web subagent, primary sources):
  - Dominant multi-hop definition: HippoRAG family passage-set R@k (k=2,5) and AR@k (all gold
    retrieved), exact passage identity (text equality in code), mean per question; no-gold scored
    0 in HippoRAG code, filtered in KILT. GFM-RAG reuses it. IRCoT: title-set recall, unranked,
    budget 15. KILT: page-level provenance sets. FlashRAG: answer-string-in-context recall plus
    document-id recall. MultiHop-RAG: fact substring (whitespace-stripped) Hits@4/10, MAP/MRR@10,
    paper vs code disagree (fraction vs any hit). FRAMES never defines its recall. RAPTOR, MS
    GraphRAG, LightRAG, PathRAG, StructRAG, ToG, G-Retriever report no retrieval recall.
  - Chunk-size fairness: only Chroma (token IoU/precision) and an F1@k argument (2410.13070);
    no standard fixed-token-budget recall found.
  - Citation: ALCE citation recall/precision via NLI over cited passages; AttributionBench,
    ARES, RAGAS faithfulness; page-level citation scoring exists but none on FRAMES.
  - Answer matching: EM/F1 (SQuAD norm) everywhere; substring containment under many names
    (FlashRAG acc, BERGEN Match, Self-Ask cover-EM, ALCE EM-recall, LinearRAG Contain-Acc);
    LLM judges (FRAMES, BERGEN, LinearRAG); KG QA Hits@1.
  - Researcher default: span-coverage τ=1 mean per question (reduces to HippoRAG R@k when chunks
    = native passages), AR@k, retrieved tokens; fixed-token-budget variant for cross-chunker
    comparison. KILT-EM gating not re-checked.

- Benchmark-shape research (web subagent, primary sources): universal fields across benchmarks and
  harnesses are id, question, acceptable answers, metadata; choices first-class where multiple
  choice is scored (Inspect, lm-eval); corpus-bearing harnesses (FlashRAG, BEIR, KILT) keep the
  corpus as a separate collection joined by document ids; KILT provenance carries character spans.
  Molding: per-question contexts pooled into one corpus (HippoRAG); text evidence (QASPER,
  GraphRAG-Bench, MultiHop-RAG fact) string-matched to offsets; URL-only evidence document-level;
  unanswerable flags (MuSiQue-Full, QASPER, MultiHop-RAG null_query, LongMemEval _abs). Misfits:
  LightRAG/UltraDomain (no gold, win-rate protocol), LongMemEval (per-question incremental haystack),
  multi-select; open-ended generation fits structurally but not EM/F1. Risk: MuSiQue pooled titles
  may repeat (unverified), so origin uniqueness needs a check.

- Pipeline/eval interface research (web subagent, primary sources): retrieval results are
  `NodeWithScore`-style wrappers (LlamaIndex) or score-on-document (Haystack); no framework carries
  rank or producing retriever as fields; only LlamaIndex TextNode and Haystack ExtractedAnswer carry
  character offsets; Haystack DocumentJoiner/ranx fuse runs (RRF, weighted); LlamaIndex
  postprocessors unify rerank/filter; FlashRAG refiner returns strings (loses provenance), reranker
  hidden in retriever, retrieval cache inside retriever; DSPy global retriever config hides identity.
  Eval layers recur: per-sample transform (lm-eval filters, Inspect Score.answer) → per-sample score
  → reduce over repeats (Inspect reducers) → aggregate across samples with stderr → report/compare.
  Normalisation is either scorer configuration (Inspect, FlashRAG) or named filter chains (lm-eval).
  Run identity: Inspect EvalSpec/EvalSample/role_usage closest; nobody content-addresses config.
  FlashRAG silently drops raising metrics; DSPy substitutes failure scores.

## Rounds

### Round 13 owner answers (storage topic, checkpoint, 2026-11-08)

- Viewer rule: **remove "every read takes a Viewer", or at least allow / default to no-op until
  revisited.** Applied: P15 (viewer optional, omitted means no access filtering).
- ST1 (answered, owner's own direction): **rebuild BM25 to require a store that supports it**,
  enforced through types/interfaces; Postgres does not support it natively (extensions to try
  eventually). "Via <storage>" matters for measurement, like the other exchangeable blocks.
  **Keep reference implementations** (bm25s/HippoRAG) even when they do not map cleanly yet.
  Differs from both Claude (store-managed with bm25s as memory index) and peer (both paths) by
  making store capability a typed requirement.
- ST2 (answered in direction): a SQLAlchemy-level generic default for indexes and queries where
  SQLAlchemy supports it, overridable per backend; later stages such as RRF may be Python or
  SQLAlchemy→SQL, and both must be possible and tested. Typed capability requirements are wanted,
  so per-capability interfaces are acceptable where they enforce support.
- ST3: "via <storage>" is part of what is measured (agrees with Claude and peer).
- Policy: **easy generic path plus override points** (below).
- Collection isolation via database tables for clean benchmarks, despite management overhead;
  index rebuilding and management come on top.
- Direction: start expanding with sophisticated example setups and satisfy more of them over
  time, showcased for all persona reader types.
- Note: mutation-testing runs on jolly are ongoing in parallel (P10 pilot commits landed).

### Round 12 owner answers (checkpoint, 2026-11-08)

- RT9 (answered): **keep as is**: the protocol stays at its rules (at most `k`, best first,
  visible only, filter before top `k`); tie order, determinism, `k < 1`, snapshot remain
  per implementation. Agrees with Claude; peer's `k < 1` promotion and benchmark requirement not
  adopted.
- P13 (accepted, "go ahead"): forbid unknown fields for now. Owner wonders whether users should
  be able to adapt records; follow-up once everything is more mature (Q35, deferred).
- P14 (accepted, "go ahead"). Owner: a sources query may take several collection ids, maybe
  later (recorded with Q33; not in P14). BM25's constructor-bound collection is provisional
  until RT10 settles.
- RT10 (not answered): explore further before storage: expand options and tradeoffs, starting
  with detailed walkthroughs. Investigation launched.
- Direction: storage interfaces as the next main topic. Docs gap noted: concepts such as Viewer
  have no concept page, only API reference.

### Round 11 owner answers (persona wave, checkpoint, 2026-11-08)

Questions from the [persona wave](../personae/runs/2026-11-08-persona-wave.md); session and peer
(gpt-6.1-sol) answers in the question files.

- Q34 (answered): **reject unknown fields** ("Reject") on Source and Chunk; RetrievalHit
  included, as presented. Agrees with session and peer. Implementation is P13 (needs acceptance).
- Q33 (answered): **queries select / filter on collection; optimize individually per collection
  only; hits count and are returned only from their own collection.** Closer to the peer's
  scoping than the session's docs-only answer, and stricter than the peer (no all-collections
  option). Derived: `sources()` requires a collection; BM25 indexes and computes statistics over
  one collection; no cross-collection search for now. Open follow-up: whether the collection is
  fixed when a retriever is built or chosen per query (RT10). Implementation is P14 (declaration
  under review).
- RT9: unanswered; stays open.
- Owner instruction (global, not repo): do not mention omitting the harness's co-author trailer;
  recorded in the owner's global agent instructions.

### Round 8 owner answers (checkpoint, 2026-11-07)

- RT5 (answered): **(a) `HIPPORAG1` default "for now"**; agrees with session and peer.
- RT7 (answered): **(c)** global statistics over the declared corpus for now, leak documented,
  viewer-scoped indexes later. **Policy: simpler version now, full privacy suite eventually**
  (scope: access/privacy features; tradeoffs documented and fixable later). Applied: no memoized
  visibility; each call reads `sources(viewer=)` (session had proposed a memo; dropped as the
  less simple version).
- RT8 (answered): tokenizer is part of indexing; stemming etc. later, possibly moving towards
  database-level analysis where supported. Applied: P8 tokenizer has pattern and lowercase only;
  `IRCOT` (stopwords, possessive, Porter) and the PyStemmer dependency are deferred, not dropped.
- BE12 (answered): **leaning (b)**, peer's functions with evidence resolved to Source ids during
  preparation. Retrieved characters: **unique source characters, overlaps not counted twice**.
  Owner asked why double counting was considered (answered in chat: delivered text is a reader
  cost, which belongs with LLM usage). Owner also floated a gold-overlap proportion; not decided,
  asked as a follow-up (it is BE3's named character-coverage variant).
- P8, P9: **go** (declarations as adjusted by these answers).

### Round 8 (RT5 reopened, RT7, RT8, BE12): session assessment before peer (2026-11-07)

Drafting P8/P9 declarations in [retrieval spec](../specs/retrieval.md). Facts: the store exposes no
per-source grants, only `sources(viewer=)`; 15 of 16 gold-bearing fixtures have one whole-text
segment per document (qasper has up to 22), and fixture texts start with `title\n`; BE15/BE16
(layering, run records) remain unanswered, BE6 run identity in backlog.

- RT7 (index corpus, access and statistics scope): `BM25(store, *, viewer, preset)` indexes the
  current chunks of every source the *indexing* viewer sees; that set is the term-statistics
  scope. Each call masks to the *query* viewer's source ids (from `store.sources(viewer=)`,
  memoized per principal set, snapshot semantics). Global statistics = an indexing viewer that
  sees everything (benchmarks: one public viewer, no difference); exact private statistics = one
  index per principal set. Alternatives: caller passes chunks plus an access map (store-free,
  duplicates access); new store capability exposing visible ids or grants.
- RT8 (tokenizer): before research, leaned bm25s tokenizer + Lucene stop list + Porter. After the
  research below: our own small tokenizer (lowercase, optional possessive strip, `\w+` regex keeping
  one-character tokens, stopwords, optional PyStemmer stem), bm25s for scoring only, our own
  mask/drop/stable-sort ranking; presets documented as approximations.
- RT5 **reopened by new evidence**: round 6 stated HippoRAG 1 used the ES `english` analyzer; it
  used the `standard` analyzer (lowercase only) on one `title\ntext` field. IRCoT used `english`
  on separate title and paragraph fields, summed. Session now recommends a `HIPPORAG1` default
  (matches the fixtures' source and text format, and HippoRAG reports R@2/R@5), with `IRCOT`
  (one-field approximation) and `BM25S_DEFAULT` as presets.
- Research (web subagent, observed with bm25s 0.3.16 / PyStemmer 3.1.0 in a scratch env; primary
  sources): bm25s MIT, numpy-only core; `lucene` formula equals Lucene's (hand-checked); default
  k1 1.5; default regex drops one-character tokens; "en" stopwords equal Lucene's 33-word set;
  `weight_mask` multiplies scores, masked documents still returned at 0; k > N raises; ties via
  argpartition, jax backend changes tie order; empty corpus and stopword-only queries raise (#214,
  #202). ES `english` = standard tokenizer, possessive, lowercase, `_english_` stop, Porter;
  Lucene doc lengths lossy (one byte); default 1 shard since ES 7, so statistics were global.
  PyStemmer `porter` (1980) differs slightly from Lucene's Porter release-3 code.
- BE12 (recall scorer interface, P9): a `RetrievalScorer` Protocol `__call__(hits, evidence, /)
  -> float | None` (None = no gold), configured with `k` and an explicit evidence-key → Source id
  binding; span-coverage R@k and all-gold R@k first; retrieved characters; `mean` aggregation
  reporting eligible/excluded counts, zero-counting option. Full BE15 layering not built now.
- Session decisions (not asked): ties broken by (source id, ordinal); zero-score hits dropped;
  fewer than k hits allowed; `k < 1` raises; retriever fingerprint covers settings only, index
  content identity waits for BE6/BE17; unknown evidence key raises; a `WholeText` chunker for the
  example (HippoRAG passage identity on whole-segment fixtures).

Round 8 peer: gpt-6.1-sol (codex), review `2093cf26166c43c998114f9d3709ff77`, full JSON read (brief
only, no repository access). Falsifications (executed in a standalone sketch): hidden score 100 vs
visible 2/0 with k=5; zero-only, empty corpus, k=0; three-way ties at the cutoff; adjacent, gapped
and overlapping spans; cross-source offsets; best alternative vs pooled items; exclude vs zero
denominators (1/2 vs 1/3); overlapping chunks in retrieved characters; hidden document changing
visible scores. Not verified: bm25s/ES facts (taken as given), real adapter paths, costs.

- RT5: **agrees with session**: default to the HippoRAG-standard-like approximation, named as an
  approximation, other configurations as presets. No decision impact.
- RT7: **agrees** (store API, declared corpus viewer, snapshot, intersect visible ids before
  ranking). Divergence: peer reads `sources(viewer=)` per query except for a fixed benchmark viewer;
  session memoizes per principal set. Session keeps the memo: grants of a stored source cannot
  change (conflicting re-add raises, no revoke), and later sources are not in the snapshot anyway.
  Peer finding adopted as a question: private-corpus statistics is a separate owner decision;
  "global" means global over the declared corpus, not the store.
- RT8: **agrees** (own small tokenizer as data settings, bm25s scoring only, own selection and
  ordering). **Unique defect**: dropping nonpositive scores is wrong for methods with negative idf
  (robertson) → spec now drops by token match. Peer's `k=0 → []` rejected: owner prefers raising on
  invalid input and `k=0` has no use. Peer's longer tie key (start, text) rejected: `(source_id,
  ordinal)` is unique within one snapshot (one current chunk list per source).
- BE12: **divergence**. Peer: plain functions `score_recall(hits, resolved_evidence, *, ks) ->
  dict[int, RecallAtK]` and `summarize_recall`, evidence resolved to Source ids once during
  preparation (missing key fails before any retrieval), result records with explicit denominators.
  Session: scorer classes configured with `k` and the key map. Added verification: no-gold
  questions still count retrieved characters; summary reports gold-eligible and denominator counts.
  New sub-question from peer: retrieved characters = delivered text (overlaps count twice) or
  unique source characters.

### Round 7 owner answers (checkpoint, 2026-11-07)

- BE18 (answered): **(b)** nullable `Source.external_id`, unique per collection where set. Owner chose
  it over session and peer (both (a)); dissent recorded. Follows from settled identity: the field
  stays outside the Source id, so an equal id with a different external id is an unequal duplicate
  and raises. Consequence flagged (BE19): two text revisions of one document cannot both carry the
  same external id; revision semantics stay with the history questions.
- RT1/RT2 (answered): `RetrievalHit(chunk, score | None)`, list order is rank; **(b)**
  `__call__(query: str, /, *, viewer: Viewer, k: int)`; fuser, reranker, oracle get their own inputs.
- RT3 (answered): **(a)** store-owned grants keyed by Source id; `Viewer(principals: frozenset[str])`;
  `"public"` an ordinary principal; empty principals see nothing; time later.
- RT6 (answered with change): no existence leak, missing policy denies, grants written atomically
  with sources, equal repeat no-op, conflict raises, no revoke yet. Owner: result types (None) fit
  sometimes but must always be checked; **prefers raising here**: `source(id, *, viewer)` raises the
  same error for missing and invisible. Applying it to `chunks()` of an invisible parent goes into
  the P6 declaration for owner review.
- RT5 (answered): default preset exactly as option A.
- P5 declaration (approved): implementation starts.

### Round 7 (BE18, RT1/RT2, RT3, RT6, RT5): session assessment before peer

Facts gathered: legacy document ids are unique in every fixture; no fixture has duplicate texts;
titles repeat (or are missing) in many; `Chunk` already carries `origin`, so a span scorer can
match `evidence.document` against `hit.chunk.origin` without a store read. Record-types decision:
collection scope is separate from access permissions. Store reads today: `source(id)`,
`sources()`, `chunks(source_id)`, none take a Viewer.

- BE18: validated origin (no new field): the benchmark binding checks each evidence key resolves to
  exactly one Source origin in the corpus. Alternatives: nullable `external_id` outside the id,
  store-enforced unique per collection; same inside the id.
- RT1/RT2 (revised with consumer context): `RetrievalHit(chunk, score | None)`, list order is rank,
  producer recorded by the stage; call `__call__(query: str, /, *, viewer: Viewer)`, because query
  transforms produce strings and the retriever needs nothing else of `QuestionInput`.
- RT3: store-owned access keyed by Source id, `Viewer(principals)` only; time later.
- RT6: every read takes `viewer`; an invisible source reads exactly like a missing one (no
  existence leak); a source without access policy is invisible; access written with the source.
- RT5: ask which part of round-6 option A the owner excludes.

Round 7 peer: gpt-6.1-sol, review `c047f9c1bcbf400d94bf457f234e5905`, full JSON read (brief only, no
repository reads). Falsifications: same-origin text revisions; same-title paragraphs; two Sources
per key; fusion/oracle through a string Retriever; stale stored ranks; forbidden chunks outranking
visible ones; conflicting grant sets; multi-span graph summary; public Viewer over private gold.
- BE18: **agrees with session** (benchmark-local origin validation, no field), with a unique
  argument: a store-enforced unique origin/external id would forbid text revisions of one document
  coexisting under one origin, so uniqueness belongs to the selected corpus. Missing alternative
  kept: explicit native key → Source.id binding when key and locator differ. Changed framing.
- RT1: agrees. RT2: **divergence on k**: peer `(query: str, *, viewer, k)`, k per call; session k in
  `__init__`. Unique challenge adopted: one shared output type, separate input Protocols for
  fusion, reranking and oracle (session already had a separate oracle).
- RT3: agrees; adds `public` is an ordinary principal, empty principals see nothing.
- RT6: agrees (absent = invisible = policy-less); peer `source(id) -> Source | None` (today raises
  KeyError); access written atomically with sources as a Source.id → grants mapping, equal repeat
  no-op, conflict raises, no update operation yet. Added verifications: forbidden-outranks-visible
  integration case; the evaluation Viewer must see every gold Source (first path).

### Round 6 owner answers (checkpoint, 2026-11-04)

- Q1/BE1 (answered): **mixed**: nested `QuestionInput`, the small `QABenchmark` bundle
  (`corpus(collection_id)`, `questions()`) and evidence as alternative sets `list[list[Evidence]]`.
- Q2/BE2 (partial): origin is meant to be the native key, but it is not checked unique. Owner
  floats an extra nullable field (working name `external_identifier_uq`), unique where non-null.
  Follow-up BE18: field or validated origin; inside or outside the id; uniqueness scope/enforcer.
- Q3/RT1–RT2 (not answered): owner needs the surrounding context: RetrievalHit producers,
  consumers and their constraining shapes. Re-present with a walkthrough.
- Q4/RT3 (not answered): owner accepts that Viewers are due now; asks for a contextual walkthrough
  of the surrounding mechanisms. Re-present with a walkthrough. Owner noted grill-me already
  requires orienting context; the round-6 context was too thin (session error).
- Q5/RT4 (answered, "mostly A"): **policy: established baselines are offered as configurable
  named presets and remain tunable** (scope: all baselines/techniques). Applied: bm25s with an
  IRCoT/ES-like default preset (k1 1.2, b 0.75, English stopwords + Porter, global statistics, mask
  before top-k, drop zero scores) and the bm25s-default/plain-tokenizer settings as another preset;
  every parameter configurable. Which part of A "mostly" excludes is unknown → RT5 follow-up.
- P5 (accepted, "go ahead"): per the AGENTS.md gate this starts with the exact declaration draft
  and peer critique; implementation waits for owner approval of that declaration.

### Round 6 owner direction (checkpoint, 2026-10-30)

- Owner: build the base BM25 ingestion example and naive/trivial options along the way; document
  open ingestion items (done `e4654d1`: Q28–Q33, DF1–DF3, LQ1–LQ2), revisit later; docs, not GitHub
  issues. Owner thought closed-book needs no LLM; corrected: closed-book needs an LLM but no
  retrieval; the LLM-free path is BM25 + evidence recall. **Policy: lowest complexity first; avoid
  needing an API key for now** (owner can provide one). Applied: first measurement is BM25 R@k.
- Research (web subagent, primary sources): bm25s MIT, active, Lucene variant default k1=1.5 b=0.75,
  `weight_mask` filters before top-k, used by HippoRAG 2 and FlashRAG; rank_bm25 unmaintained;
  Pyserini needs JVM + heavy deps; tantivy fixed k1/b; SQLite FTS5 fixed k1=1.2/b=0.75, no stopwords,
  SQL WHERE pre-filters; HippoRAG 1 used ES english analyzer (k1 1.2, b 0.75) via IRCoT; HippoRAG 2
  bm25s with unstated settings; published numbers differ 1.4–3.4 R@5; tokenizer ≥ k1/b ≫ variant
  (Kamphuis 2020, bm25s paper). ACL: viewer principal set ∩ document allow-set, filter before
  ranking, ES DLS keeps global IDF (term statistics leak); as-of is another filter conjunct.
  Recommendation: bm25s, lucene, k1 1.2 b 0.75 pinned, English stopwords + Porter stemmer, title+text,
  drop zero-score hits after masking; Viewer(principals); global IDF for benchmarks.

Session assessment before peer (round 6: BE1, BE2, RT1/RT2, RT3+Q28, RT4):
- BE1: QAQuestion with list fields, flat answers and evidence (alternatives later); a small
  `QABenchmark` with `corpus(collection_id) -> Dataset[Source]` and `questions() -> Dataset[QAQuestion]`.
- BE2: benchmark adapters set `Source.origin` to the native document key; Evidence references it;
  uniqueness validated at load; Q29 may later move the key into provenance.
- RT1/RT2: `RetrievalHit(chunk, score | None)`; `Retriever.__call__(query: RetrievalQuery, /)` with
  `RetrievalQuery(text, viewer)`; k in `__init__`.
- RT3+Q28: `Viewer(principals: frozenset[str])`; `Source.access: list[str]` required; chunks inherit;
  access outside ids, so an access change is a history question (Q30); no as-of yet; global IDF.
- RT4: bm25s with pinned lucene k1 1.2 b 0.75, stopwords + Porter stemmer, built from chunks with
  their source access; mask before top-k; drop zero scores.

Round 6 peer: gpt-6.1-sol, review `95db7880fa8342b8b991f335601f11be`, full JSON read.
Falsifications: Source id/insert-only vs ACL fields; duplicate titles across fixtures (observed in
squad, squad_v2, musique, musique_full); answer-bearing metadata; 540 questions, 249 without gold;
220 questions with candidate_chunk_ids; segment bounds; zero-score masking counterexample; changed
viewers/times/contexts/empty tokens/ties. Dispositions:

- **Rejected false positive**: peer could not reproduce the legacy gold recipe (704 references).
  Session re-ran the documented recipe this session: 704 of 704 resolve (observed).
- BE1: **divergence**. Peer nests the public `QuestionInput` inside `QAQuestion` (structural gold
  boundary; adopted by session as better), evidence as alternative sets `list[list[Evidence]]`, split
  span/document evidence types, and `QABenchmarkDataset` as a plain alias over `Dataset[QAQuestion]`
  composed with a separate corpus. Session keeps flat evidence and a small bundle.
- BE2: **divergence**. Peer: explicit adapter-built native-key → Source.id binding, validated;
  duplicate titles observed in four fixtures (unique evidence against title-as-origin). Session:
  origin = native key, validated unique; now limited to adapters whose keys are unique.
- RT12: minor divergence: peer `__call__(question, /, *, viewer)`; session one input record.
- RT3: **divergence, unique defect**: an access field on Source conflicts with id-derived identity
  and insert-only writes (session had flagged it as a Q30 question; peer resolves it). Peer: store-owned
  `SourceAccess(allow, valid_from, valid_until)` keyed by Source.id, immutable snapshot per
  store/index, `Viewer(principals, as_of)`; all reads take `viewer=`; missing policy denies.
- RT4: **divergence**. Peer: bm25s lucene k1 1.5/b 0.75, plain casefold alphanumeric tokenizer, no
  stemming/stopwords (fewest dependencies), viewer-scoped statistics by physically indexing only the
  eligible projection, temporary index for restricted contexts. Session: k1 1.2/b 0.75 with English
  stopwords + Porter (closest to ES/IRCoT/HippoRAG 1), global statistics, mask then drop zero scores.
  Peer's masking counterexample is handled by dropping zero scores; recorded as added verification.

### Round 5 owner answers (checkpoint, 2026-10-29)

- Q24 (answered): option (a). One current chunking per source; `chunks(source_id)` returns only the
  configured chunker's chunks, ordered by the per-source-unique ordinal; changing the chunker clears
  and recomputes the source's chunks (cache makes expensive state fast to reproduce). (b)-like
  membership may return with benchmark run design (randomness, variability).
- Q25 (answered): agrees with (c): insert if absent, equal duplicate no-op, unequal duplicate raises;
  cache unaffected. Derived with Q24: chunks are not insert-only; a write replaces the source's
  whole chunk list. Old Source versions remain (new text = new Source id).
- Owner asks whether to look into the unclosed SQLite connection warnings (question; assessment
  given, no fix applied).
- Note: chunks are derived records, so clearing them is consistent with the history requirement,
  which the session reads as applying to facts and sources; flag if the owner disagrees.

### Round 5 (Q24 re-presented, Q25 re-presented, Q26, Q27)

Session assessment before peer: Q24 one chunking per source per collection (experiments compare
chunkers in separate collections; no membership record); Q25 insert-if-absent, equal duplicate
no-op, unequal duplicate error, never delete; Q26 producers (Utf8File, MarkdownFolder,
MultiHopRAGCorpus) take `collection_id` in `__init__`, Source requires it; Q27 id derived during
validation, supplied id must match, records frozen.

Peer gpt-6.1-sol, review `4254cb6d42c34fce9021d55e9c5dea3b`, full JSON read. Falsifications:
coexisting chunk sizes 4/8/20 by id; two histories with identical chunk unions; empty result
invisible in the union; A→B→A observations indistinguishable; MemoryStore alias mutation
(observed); redundant Chunk.origin vs equal-id assumption; one collection per chunker.

- Q24: **divergence**. Peer: ordered `ChunkingResult(source_id, chunk_ids)` membership (no chunker
  identity), because the chunk union cannot recover one result or an empty result. Session: separate
  collections; peer objects that duplicates Sources and fails same-Source coexistence.
- Q25: agreement; peer adds full-value comparison, race-safe insert, parent/slice/origin validation.
- Q26: agreement, keyword-only `collection_id` on producers; chunkers copy it from the Source.
- Q27: agreement; peer observed the MemoryStore alias mutation, which freezing fixes (unique defect
  confirmation of a known backlog item).

Implementation decision (session, within the owner's "go ahead with deterministic ids"): proceed
with Q26/Q27 as agreed by session and peer; leave the store write contract (Q25) and membership
(Q24) for owner answers. With derived ids, replace-by-id of an equal record is a no-op, so the
store change can follow separately.

### Round 4 owner answers (checkpoint, 2026-10-29)

- Q22 (answered): one id per exact text version. The fingerprint may share behaviour with the id or
  be partly based on it, given its attributes work out. **Policy: no timestamp fields in any id or
  fingerprint** (scope: all record ids and value fingerprints).
- Q23 (answered, premise corrected): deterministic cross-installation benchmark record ids are not a
  requirement; the owner never formulated it (it came from the session's framing). Resolves the
  divergence: collection ids are persisted UUIDv7 for all corpora; no manifest-published ids, no
  derivation from corpus identity.
- Q24 (partial): agrees chunker identity is not stored in chunk ids. Questions the ChunkingResult
  record: chunks reference their Source for provenance anyway; asks for the full question and
  original answers again. Open; re-present with context.
- Q25 (clarification): asks whether this concerns the cache or the store; cache writes should
  silently replace and cannot conflict (that would have been a hit); indexing pipelines should not
  produce store conflicts either. Open; re-present with context (it is the store).
- Q9 (answered): whole-record fingerprints with the same dependencies as the id.
- P1 (AGENTS.md trim) accepted. Deterministic ids accepted ("go ahead"); scope limited to what
  Q22/Q23/Q9 and the agreed layouts settle, while Q24's result record and Q25's write semantics are
  re-presented.

### Round 4 (Q22–Q25, Q9: identity basics) — session assessment before peer

Research (web subagent, primary sources): LangChain separates content id (uuid5 of content+metadata
hash) from `source_id_key` grouping with scoped cleanup; LlamaIndex ref_doc_id + hash upserts;
Haystack content-hash ids with DuplicatePolicy; Weaviate uuid5 via plain concatenation
(non-injective); git blob = content, tree binds path; XTDB stable `_id` + four temporal columns;
SQL:2011 `PRIMARY KEY (id, valid_at WITHOUT OVERLAPS)`; RFC 9562: SHA-256 name-based ids must be v8,
§6.13 cautions name-based primary keys (canonical encoding must be frozen). No framework puts
splitter configuration in chunk ids; coexistence via namespaces. Researcher flags the agreed Chunk
layout (ordinal but no chunker identity) as an incoherent hybrid.

Session assessment:
- Q22: Source id per text version = f(full collection id, origin, text); (collection, origin) is the
  document key grouping versions for history and provenance.
- Q23: Source gains `collection_id`; collection ids random UUIDv7 persisted by default; a benchmark
  may derive one from its corpus identity (needs id-free dataset fingerprints, Q14). Full collection
  UUID inside the hash; tag bits are locality only.
- Q24: result identity: chunk id = f(source id, chunker computation identity, ordinal, start, text);
  coexisting chunkings in one store, simple per-result reads; duplicated equal spans accepted.
- Q25: equal id + equal fields no-op; equal id + different identity fields error; no replace-by-id;
  obsolete records closed (not deleted) once temporal fields exist; ordinal overflow error.
- Q9: Source fingerprint text only; Chunk fingerprint start + text.

Round 4 peer: gpt-6.1-sol (codex), review `46079fc7b277487abf9b2966b4ffd738`, full JSON read.
Falsifications executed: A→B→A, origin/collection changes, ('ab','c') vs ('a','bc') framing,
identical chunks under different chunkers, changed output under one chunker, empty results,
ordinal boundary, cross-collection fingerprint replay, origin-reading computation, A→B→A against
history, current SQL merge/read behaviour. Dispositions:

- Q22: agreement (per-version id, exact strings, no implicit normalisation). Added verification:
  a second occurrence of A needs a temporal occurrence key separate from the Source id.
- Q23: agreement on persisted UUIDv7 and `Source.collection_id`. **Divergence**: peer rejects
  deriving benchmark collection ids from dataset content; proposes published ids in a benchmark
  manifest. Session's derivation needs id-free dataset fingerprints (Q14) to avoid circularity.
- Q24: **session revised to peer**: chunk id from output (source id, ordinal, start, text) without
  chunker identity, plus an explicit ordered `ChunkingResult` membership record. Unique defect in
  session option: chunker identity in ids still needs a membership selector to read one result, and
  duplicates unchanged chunks on code edits.
- Q25: agreement; peer added atomic publication, full-value comparison on equal ids, and the
  correct capacity (65,536 chunks: ordinals 0–65,535).
- Q9: **session revised to peer**: whole-record fingerprints include their context (Source:
  collection, origin, text; Chunk: source, ordinal, origin, start, text); cross-context reuse uses
  explicit smaller payloads. Unique defect: current Chunk fingerprint omits source_id, so a cached
  record can replay another collection's parent ids, violating Q1.

### Round 3 owner answers (checkpoint, 2026-10-13)

- AGENTS.md is bloated (complaint, no explicit ask); asks why ID migration is explicitly excluded.
  Finding: the exclusion was written in `e7ef7ad` (2026-10-08, agent consolidation of guidance) as
  a scope fence on the cache authorization, when only the Chunk layout was agreed. It is not a
  decision against deterministic IDs. Trimming AGENTS.md offered as a proposal, not done.
- The ingress session ended; its work is committed (`472b3a4` multi-argument decorators,
  `be042db`/`603921e` effective-context refresh; Q10/Q11/Q19–Q21 answered). Q12 was not advanced.
  Uncommitted files are all this session's.
- **Policy: settle open basics early** (owner): fix identity/record basics sooner rather than later,
  to keep fewer changes in flight. Scope: open record/identity/storage basics (Q9, Q12–Q14 and
  related). Applied: next round is the identity basics, ahead of RT3/LQ.
- BE14 (accepted with a gap): lifecycle accepted ("alright"); owner notes it does not say where
  datasets/predictions live between stages (memory, all at once, on demand) or whether index
  building and retrieval can be separate runs. Recorded as BE17.
- RT1, RT2, BE15, BE16: no explicit answer; remain open as presented.

### Round 3 (BE14, RT1, RT2, BE15, BE16) — session assessment before peer

- BE14: adopt the lifecycle in [interface map draft](../plans/interface-map.md); enforce the gold
  boundary by type: the pipeline receives a query record (question, choices, context), never the
  QAQuestion.
- RT1: `Hit(chunk: Chunk, score: float)`, list order = rank; producer recorded in run identity;
  fusion emits new Hits.
- RT2: `Retriever.__call__(query: str, viewer: Viewer, /) -> list[Hit]`, k in `__init__`; metrics
  slice top-k from the deepest k. Minimal `Viewer(principals, as_of)` with a public/now default.
- BE15: four layers: per-sample transform (Normaliser steps), per-sample scorers configured with a
  normaliser, Reducer across repeats, Aggregator across samples. Named profiles assemble them.
  lm-eval-style filter chains not adopted now.
- BE16: SampleRecord and RunRecord; per-sample errors recorded, never dropped; run marked incomplete.

Round 3 peer: gpt-6.1-sol (codex), review `a1347712184249d3a9dfb7431bd9c534`, full JSON read.
Falsifications: oracle under a gold-free Retriever; provenance from Chunk alone; post-ranking
Viewer filtering; stale stored ranks after rerank; R@5 from a k=2 reader; normalising evidence
offsets; unequal repeats (2/3 vs 3/4); judge failure after reader success; top-level cache flag with
nested cached components; answerable/metadata as public fields; double-counted preparation cost;
one as_of as bi-temporal snapshot. Dispositions:

- BE14: agreement on separated preparation / public execution / privileged evaluation. Unique
  defects adopted: `answerable` and free metadata can leak gold, so the public projection carries
  only question, choices, context, as_of; store reads lack Viewer today, so Retriever access safety
  needs RT3 first; cache bypass must cover nested components. Added verification.
- RT1: agreement; score optional (oracle has none); tie policy recorded.
- RT2: **session revised**: oracle is a privileged selector taking evidence, not an ordinary
  Retriever (session's map could not look up gold from a public query). Peer wraps query + viewer
  into one input item per the one-item step convention; session had separate arguments. k in
  `__init__` agreed; evaluated retrieval depth ≥ 5 recorded separately from reader consumption.
- BE15: agreement; normaliser is a child block passed into each scorer (owner's hierarchical
  shape); explicit Score/MetricSummary with eligible/excluded/failed; mean per question over repeats
  then across questions; bootstrap resamples questions. Added verification.
- BE16: agreement; per-attempt sample records, run manifest, usage by stage/role with unknown ≠ 0;
  abort on preparation/configuration/access errors, continue-and-mark-partial on sample/scorer errors.
- New: RT3 Viewer contract and Viewer-taking store reads; as_of valid- vs transaction-time.

### Round 2 owner answers (checkpoint)

- General: retrieval interfaces are not all identified, and indexing only has base blocks. Wants the
  block catalogue docs (policy above) once settled.
- BE1 (open): use lists; open to covering other benchmark formats beyond direct QA later; asks for
  the lifecycle of Evidence/QAQuestion instances (explained in chat; see "Lifecycle" below).
  Alternative evidence sets and bundle-vs-plain-composition remain unanswered.
- BE2 (open): sources will receive more provenance context. Asks why UUIDv8 implementation is not
  proceeding. Answer (facts): AGENTS.md explicitly excludes Source/Chunk ID migration from current
  authorization; Source layout width, canonical hash inputs, collection-id generation/seeding,
  construction/conflict and ordinal-overflow policy are unspecified; Source has no collection
  reference yet (membership deferred) though its hash needs full collection identity; the ingress
  workstream queued Q12 after Q10, now marked "Source inputs ready". Nothing technical blocks a
  Q12 draft; it has not been presented for approval.
- BE3 (answered): accepts the round-2 proposal (span-coverage default, named variants, no-gold
  excluded by default with zero-counting option, best alternative set, retrieved characters).
- BE10 (reopened by policy "constraints before component shapes").
- BE11 (deferred): owner ideas: quite specific collection filters; a dataset spawning multiple
  collections; the 10–20 passage setting may be a (re)ranking evaluation. Fact: HotpotQA distractor
  has 10 paragraphs (2 gold + 8 tf-idf distractors), 2Wiki 10, MuSiQue up to 20.

### Lifecycle of QAQuestion/Evidence (as explained to owner, proposal)

1. A `datasets/` adapter reads pinned upstream files, prepares document text (fixed join rules) and
   emits corpus records plus frozen QAQuestion records; evidence spans are computed against the text
   the adapter itself produced and validated (key resolves, span in bounds, evidence text matches).
2. Questions form an ordinary fingerprinted dataset; records are immutable and never stored in the
   record store.
3. A run prepares Sources from the corpus, indexes them, and keeps the key→Source binding.
4. Per question, only question text, choices and context eligibility reach the pipeline; answers
   and evidence never do (except the oracle baseline, which reads evidence by design).
5. Scorers read evidence (with the binding and retrieved chunk spans) and answers after the pipeline
   returns; results keep question id plus scores.

### Round 2 (BE1, BE2, BE3, BE10, BE11) — session assessment before peer

- BE1: frozen Pydantic `QAExample` (id, question, answers[first canonical], answerable,
  evidence: list[Evidence] | None (None = unannotated), choices, as_of, metadata);
  `Evidence(origin, start | None, end | None)`; a small `QABenchmark` Protocol bundling
  `corpus: Dataset[Source]`, `questions: Dataset[QAExample]`, evidence granularity and
  `fingerprint()`, validating that every evidence origin resolves.
- BE2: origin as key, uniqueness validated at load (adapter suffixes duplicates); independent of Q12.
- BE3: default τ=1 span coverage, mean per question, k=2,5, plus AR@k and retrieved characters;
  first variants: document-level recall, answer-in-context, MultiHop-RAG fact hits, Chroma char
  coverage/IoU; no-gold questions excluded with eligibility counts.
- BE10 (answer scoring interface): `AnswerMetric` Protocol `(prediction, example) -> float | None`,
  normaliser as a parameter; named profiles (SQuAD/HotpotQA, FlashRAG) assemble metrics.
  Retrieval-metric interface waits for the RT result type.
- BE11 (per-question context / distractor setting): separate dataset per setting rather than a
  scope field.

Round 2 peer: gpt-6.1-sol (codex), review `927468a2a2c442bc986e7f8d0ecb52f2`, full JSON read.
Falsifications run: union/gap/sliver interval assertions, no-gold denominator effect (0.5 vs 1),
alternative-set flattening (1 vs 0.5), duplicate-title dict loss, schema against MC/no-evidence/
unanswerable/KILT/context cases. Dispositions:

- BE1: **divergence**. Peer nests evidence under each gold answer (`GoldAnswer(answer, evidence)`)
  so alternative evidence sets stay alternatives (KILT); adds a `CorpusDocument(key, origin, text)`
  record and plain composition of two datasets (no bundle). Session keeps flat answers/evidence
  (first datasets have one evidence set; owner asked for simplicity) and a small bundle. Adopted
  from peer: per-evidence `granularity` + `locator` (records how evidence is offered, BE4), nullable
  evidence/answerability, `context` keys (BE11). Added verification.
- BE2: **divergence persists**: peer benchmark-local key via CorpusDocument; session origin with
  validated uniqueness. Peer's duplicate-title counterexample adds a load-time uniqueness check.
- BE3: agreement; peer added max over alternative evidence sets, distinct profile names (not one
  "R@k" label), no-gold excluded by default with explicit zero-counting option. Added verification.
- BE10: agreement on separate scorer callables + normaliser; peer: reproduction profiles keep
  character-substring containment, token-boundary is a separately named project profile.
- BE11: **session revised to peer**. A separate dataset per setting cannot express per-question
  scope; distractor settings need per-question eligible document keys enforced before ranking
  (unique defect in session's option). Pooling is a distinct, recorded setting.

### Round 1 owner answers (checkpoint)

- BE1 (partial): direction (b), but as an interface: a `QABenchmarkDataset`-like type, since
  many benchmarks share close-enough shapes that can be molded. Needs follow-up research and
  questions; do not overcomplicate. Open.
- BE2 (not answered, premise challenged): owner believed deterministic UUIDv8 Source ids were
  settled and implemented; asks to revisit their state first, noting collection-id stability depends
  on the dataset–storage linkage, whose API is not fully defined. Finding (verified in all refs,
  including branches, the runner-documentation worktree and remotes): **no UUIDv8 code was ever
  committed**; Source/Chunk/Collection use `uuid7`. Agreed on 2026-10-07 (`6c3c890`): Chunk payload
  `[collection 16][source prefix 42][ordinal 16][fingerprint 48]`, A→B→A Source recovery, ≥24
  collection-tag bits for Source. Still proposal/open: Source layout `[collection 24][scoped
  fingerprint 98]`, canonical hash inputs, collection-id generation/seeding, construction/conflict
  policy, ordinal overflow. Tracked as Q12/Q13 in the concurrent ingress workstream.
- BE3 (partial): direction (b), top-k must cover the gold span; make it easily configurable (policy);
  research how most papers count first. Open pending research.
- BE4 (answered): use each dataset's native granularity and record how it is offered. For page-only
  provenance, citing the correct page counts; datasets with finer provenance are scored more
  strictly. Research further. Later: agent-assisted "is this answer correct" (RAGAS-style)
  evaluation. Session note: this is close to the peer's option (c).
- BE5 (answered by policy): offer options behind an interface; commonly used academic variants
  available. Interface design is a follow-up question.

### Round 1 (BE1–BE5)

Session assessment recorded before reading the peer:

- BE1: one plain Pydantic QA record in `datatype/` (question, answers incl. aliases, gold evidence,
  answerable, metadata); QA dataset = `Dataset[Question]`, composed separately from the corpus
  `Dataset[Source]`. Limited to QA; extraction keeps its own types.
- BE2: gold references `Source.origin` as the dataset-owned key; uniqueness validated within the
  corpus. Avoids Q12 and any new field.
- BE3: proportional coverage (mean covered fraction per gold span) as primary R@k, since it equals
  HippoRAG R@k when chunk = passage; also report all-complete AR@k and retrieved characters.
- BE4: paragraph-level canonical (HippoRAG comparability); dataset loaders regenerate fixtures,
  mechanical legacy conversion only as cross-check.
- BE5: SQuAD normalization, max over aliases, HotpotQA yes/no rule, token-boundary containment.

Peer: gpt-6.1-sol (codex), review `2640da6f0f5e4b719ecf322f046db963`, full JSON read. Ran
interval/normalization counterexamples (complementary chunks, duplicate chunks, one-char gap,
oversized chunk, length weighting, no/not, empty normalized gold, Unicode offsets, duplicate keys).

Dispositions:

- BE1: agreement; peer added tri-state answerability, absent vs explicitly empty evidence, a
  separate page-level evidence form, and an external sample key (added verification).
- BE2: **divergence**. Peer: dataset document key bound to the actual run-local Sources; do not
  assume origin unique; validate prepared text by digest; missing/ambiguous keys are input errors.
  Session keeps origin-as-key but adopts validation of uniqueness and text digest (added
  verification); separate key field remains the peer's alternative.
- BE3: **divergence, session revised**. Peer: strict full coverage (τ = 1) primary R@k, with
  proportional coverage and all-evidence recall alongside, equal weight per span, duplicates still
  occupy ranks, plus retrieved-character volume. Peer's oversized-chunk counterexample (unique
  defect in session view: coverage alone rewards huge chunks) and owner's "full" wording move
  session to the peer's primary.
- BE4: **divergence**. Peer: canonical coordinates, native granularity (sentence stays sentence,
  paragraph stays paragraph, pages separate). Session: paragraph canonical for comparability.
  Both agree legacy fixtures convert mechanically to paragraph spans now.
- BE5: agreement on token containment; peer added strict categorical yes/no and a separately
  labelled dataset-native profile for reproductions (added verification).

## Implementation proposals

- **P1 AGENTS.md trim** (accepted 2026-10-29): committed `4e64b98`. Per-approval history removed;
  approval scope lives in specs; no-timestamp/no-manual-version rule added. Rules unchanged.
- **P2 deterministic ids** (accepted 2026-10-29, "go ahead"): `datatype/ids.py` (pure UUIDv8
  derivation), frozen Source/Chunk with derived/validated ids, `collection_id` on both, Chunk
  `ordinal`, fingerprints with id inputs, producers take `collection_id`, SQL columns, tests/docs/spec
  migrated (docs and tests by a scoped worker, reviewed by session). Out of scope: Q24 membership,
  Q25 write semantics, temporal history. Worker also fixed a pre-existing fingerprinting failure for
  PEP 695 generic Protocols (`Utf8File.fingerprint()` raised); session extended it to hash lazy
  bound/constraint/default definitions.
  Verification (observed): 332 passed, 90% branch coverage, ty, Ruff lint/format, cargo check/test,
  strict MkDocs; examples/naive.py and examples/cached_pipeline.py ran.
  Cross-model diff review gpt-6.1-sol `965d356755ca4eafa1c5c499c1c6ccd3` (1,124-payload packing
  check, tag-collision search, framing probes, TypeVar probes, frozen bypasses, SQL tampering):
  unique defect, chunk digest lacked the full collection id (16-bit tag collision let a chunk with an
  inconsistent collection share an id) → fixed with regression; unique defect, parameterized
  TypeVar bounds failed → fixed; added verification, independent layout vector test; nits: inlined
  single-use helper, removed duplicate assertion; parentheses nit not applied (cosmetic).
  Remaining known limit: `model_copy(update=...)` bypasses validation (documented; SQL reads reject).
  Fresh-context Claude review: unique defect, the round-5 edit had deleted the owner's Q7 record
  from the question file (session's slice error) → restored from HEAD; unique defect, TypeVar
  hashing still evaluated bounds eagerly (NameError for type-checking-only names) and missed
  ParamSpec/TypeVarTuple/old-style defaults → evaluators now hashed like `__annotate__`, test covers
  all; docs overstated id reproducibility without a reused collection id → fixed in source,
  collection, store, fingerprints pages and naive.py; stale handoff/identity spec lines fixed;
  Q26/Q27 added to the question file; store.md now names the missing parent checks; nits applied.
  Committed `14d5b9f` after rerunning all checks (332 passed, 90% branch coverage).
- **P3 store write contract** (accepted 2026-10-30, implemented): `add_sources` insert-only with
  conflict errors; `replace_chunks(source_id, chunks)` replaces `add_chunks`; `chunks` ordered by
  ordinal. Peer gpt-6.1-sol `5aea51ff9b27409fb8eb8ffd75f73c7a` added verification: check conflicts
  before deleting, include intra-batch conflicts, bound empty spans to the source length, consume
  iterables fully before mutating, serialize concurrent replacements (SQL transaction; memory store
  single-threaded).
- **P4 SQLite connection cleanup** (accepted 2026-10-30, implemented): `SQLAlchemyStore` owns an engine with no `close()`;
  file-backed tests leave pooled connections for GC (warnings under coverage in two store tests,
  attributed by GC timing to a third test).
- P3/P4 result: `store/checks.py` shared checks; `add_sources` insert-only; `replace_chunks` replaces
  `add_chunks`; `chunks` ordered by ordinal; `SQLAlchemyStore.close()`; tests close stores. Docs
  synced by a worker (store guide, decisions, flow, record-types spec), inspected by session.
  Cross-model diff review gpt-6.1-sol `d2f558a782ab4715bc25f64cba85ad41`: unique defects, chunk-id
  conflicts were checked only within the target source, and negative starts passed the slice check
  (via `model_copy`) → both fixed with tests; added verification, failing source iterable and
  unknown-source precedence tests, protocol now documents chunk-id conflicts; nits partly applied.
  Not tested: rollback after SQL deletion (no reachable post-delete failure after the global id
  check) and concurrent SQL replacements (relies on SQLite transaction serialization).
  Verification (observed): 360 passed, 90% branch coverage, no ResourceWarnings, ty, Ruff, cargo,
  strict MkDocs, examples/naive.py ran.

- **P5 QA records and legacy fixture loader** (accepted 2026-11-04): declaration drafted in
  [benchmark spec](../specs/benchmark.md), peer `7ab5b020457144abaf7832b011016aec` dispositions
  recorded there. Declaration approved 2026-11-07;
  **implemented**. Plan was: `datatype/question.py`, `datasets/benchmark.py`, `datasets/fixture.py`.
  Reviews: simplicity reviewer (private `_documents`, simpler test helper → applied; dropping `...`
  after docstrings rejected, store Protocols use the same form; its peer gpt-6.1-sol `dfdda3a7…`
  no findings, no impact); general reviewer (no must-fix; segment-error path prefix and null-qtype
  nits not applied, no fixture affected; its peer gpt-6.1-sol `5560a063…` re-ran checks and 704
  hashes, no findings, no impact). Mutations (no `extra="forbid"`; decode by position) turn tests
  red. Verification: 376 passed, 91% branch coverage, ty, Ruff, strict MkDocs, naive.py. Docs:
  `docs/concepts/benchmark-inputs.md`, flow.md, README, concepts index (docs agent; inspected).
- **P6 `Source.external_id`** and **P7 Viewer and access**: declarations drafted in
  [source access](../specs/source-access.md), peer gpt-6.1-sol `583e06a2…` dispositions there.
  **Approved by the owner 2026-11-07 ("P6 go, P7 go"); implemented.** Reviews and dispositions in
  the spec (unique defects fixed: SQL foreign-key insert order, bare-string `allow`). Verification:
  390 passed, 91% branch coverage, store modules 100%, ty, Ruff, cargo, strict MkDocs, examples.
  Docs: store page "Who may read", source page "External id", fingerprints, flow, decisions,
  collection, benchmark inputs (docs agent; inspected). Next: P8 BM25 retriever (`(query, *, viewer, k)`, presets) and P9
  recall scorers with the first BM25 R@2/R@5 example.

- **P8 BM25 retriever** and **P9 recall scorers** (owner "go P8, go P9", 2026-11-07, declarations as
  adjusted by round 8): **implemented**, [retrieval spec](../specs/retrieval.md) holds the approved
  declarations and review dispositions. Defects fixed with red-before-fix regressions: capture
  groups (peer `d4dc780a…`), unbounded k1/b (peer and general reviewer), empty-match tokens (general
  reviewer). First measurement (observed): HotpotQA fixture, HIPPORAG1, WholeText: R@2 0.600,
  R@5 0.775, AR@2 0.300, AR@5 0.600; BE21 added character recall CR@2 0.563, CR@5 0.747. Next
  candidates: IRCOT preset with stemming;
  dense retrieval (DF) or LLM protocol (LQ1) for closed-book/oracle baselines.

- **HotpotQA reference dataset** (owner request 2026-11-07, implemented): `datasets/hotpotqa.py`,
  shared `datasets/files.fetch`, `utils/paths.cache_home`. Full protocol, HIPPORAG1, WholeText,
  passage gold (observed): R@2 0.562, R@5 0.732 (HippoRAG Table 2 BM25: 55.4 / 72.2; corpus-file
  equivalence not established); sentence gold R@2 0.571, R@5 0.737. Cross-model diff review
  gpt-6.1-sol `ff93fc969e244bbfb9caefa3c14b55c5` (two-process races, Unicode offsets, XDG
  variants): unique defect, concurrent downloads shared one `.part` file and could publish a
  partial file → per-call temporary file, race regression red before the fix (observed); unique
  defect, negative sentence indices accepted → bounds check, test; a test filtered evidence and
  could miss extra items → exact comparison; nits applied (single dedupe, inline selector).

## Lasting documentation targets

Contracts: new `docs/specs/benchmark.md` (and retrieval/LLM specs as they arise). Questions:
`docs/plans/questions/`. Implementation state: `docs/flow.md` and concept guides.

## P16 implementation checkpoint (2026-11-11)

Owner: “continue the session $grill-me style. go ahead P16”. P16's text-search
contract and implementation kickoff are approved as drafted in `docs/specs/text-search.md`.
Sequential mode continues in the existing checkout on `main` (repository rebuild policy).

Scope: independent `TextSearchStore` capability; snapshot BM25 on memory and generic
SQLAlchemy stores; native SQLite FTS5 override and its actual settings; collection isolation,
atomic rebuild, literal OR queries, optional Viewer before top-k, persisted-setting checks.
Standalone BM25 remains the reference. No dense search, fusion, native Postgres extension,
new CLI, or benchmark-run identity design.

Plan: scoped worker owns store implementation and focused boundary/20-question fixture tests;
main session owns acceptance, review, full verification and delivery; docs sync delegated
after interfaces land. Reuse existing BM25 rather than duplicating scoring. Verify generic
Postgres against a real temporary database if local tooling permits; record any limitation.
The approved five-point fixture tolerance is a check to measure, not general equivalence.
Required checks: tests with durations/coverage, ty, Ruff, Cargo, strict MkDocs, affected examples,
independent simplicity/correctness review and host cross-model diff review. Commit and push
main at the repository stopping point, and report remote CI. New contract tradeoffs return
to the owner; no neighbouring interface is approved by this kickoff.

External recheck (web-enabled research agent, official FTS5 and SQLAlchemy docs):
FTS5 settings/statistics/query behavior support the approved design. Unique verification
addition: SQLite's legacy driver does not begin a physical transaction for DDL; native
rebuild must explicitly begin before DROP/CREATE and test rollback after DDL failure.
Sources: https://sqlite.org/fts5.html and
https://docs.sqlalchemy.org/en/20/dialects/sqlite.html#transactions-with-sqlite-and-the-sqlite3-driver .
Remote handoff-only commit `7b5e9fd` incorporated by fast-forward; no branch switch.

Observed base CI failure on `7b5e9fd` (run 42905796005): six unresolved `cosmic_ray`
imports in `scripts/mutation.py`; CI installs only default groups. Add the existing mutation
group to CI's locked sync and document it in CONTRIBUTING so all required typing checks
can actually run. No dependency or lockfile change. Local sync with that group and ty pass.

Observed PostgreSQL verification: PostgreSQL 18.6, UTF-8 databases, psycopg via
`uv run --with 'psycopg[binary]'`; 18 existing generic P16 contract cases passed
(including the 20-question fixture, R@2 0.600/R@5 0.775, equal reference hits). A temporary
pytest plugin replaced only the generic test factory with SQLAlchemyStore against an isolated
per-test database, then closed connections and dropped it. Local verification fulfills the
first-backend check; default CI remains SQLite. No native Postgres search is claimed.

Base verification for warning attribution (observed): exported `7b5e9fd` with `git archive`
to `/tmp`, ran its complete suite with its source on PYTHONPATH and the same coverage options;
559 passed and the same two unclosed SQLite ResourceWarnings at
`test_computation_cache.py::test_failed_writer_does_not_retain_payload_in_sticky_error` appeared.
These warnings reproduce on the base; their underlying allocation cause remains uninvestigated.

### Prepared next round: DF1 query/passage role (not yet presented)

Prerequisite: finish P16 and its reviews; no embedding implementation is authorized.
External research found role handling can choose model modules as well as prefixes.
Sources: https://www.sbert.net/examples/sentence_transformer/applications/semantic-search/README.html
and https://huggingface.co/intfloat/e5-small-v2 . Dense storage still needs numeric, truncation
and compatibility contracts later; Python RRF is independently designable, but its current
inputs would be lexical-only.

Session assessment recorded before peer: preserve the existing batch callable shape, binding
query or passage purpose at configuration/construction, and compose two encoders explicitly
(the same callable for symmetric models). Alternative: one callable takes a role per batch;
alternative: paired query/document methods. Recommend configured batch callables for local
reasoning and the established rule that configuration belongs in construction; paired
compatibility remains a later requirement, not something inferred from equal dimensions.
Do not introduce a new wrapper or role Protocol merely to select the operation.

Cross-model design peer unavailable after host Claude OAuth revocation; obtain a separate
fresh-context same-family independent answer before presentation.

DF1 independent design fallback (fresh-context GPT family; exact model unavailable) agrees
with configured callables after testing distinct routes, symmetric models, shared resource
requirements, incompatible pairing and future roles. Disposition: added verification of shared
resources; retain pairing risk as unresolved. Full options and sources live in the DF question
file. Present this round only after P16 delivery/verification; no embedding implementation
is accepted by approving P16.

### P16 verified checkpoint

Observed: 624 full-suite tests passed in 11.75s, including 65 text-search cases. Ty, Ruff
lint/format, Cargo check/test and strict MkDocs pass; new text-search examples ran in a
temporary directory with documented outputs. Final Postgres rerun: 18 cases passed in 1.86s.
The full review dispositions are in the text-search spec. Unique defects fixed: native
settings/MATCH read race (WAL regression), constructor annotation resolution (data-only BM25
settings module, original imports reexported), custom regex-selected NUL query terms.
Tokenizer tests strengthened after an ignored-settings mutation survived the initial suite.
Removing read BEGIN, rebuild BEGIN or native visibility each makes its regression fail.

Host cross-model diff-review selected Claude Opus 5.5 but failed with revoked OAuth; no
successful Claude result was claimed. Fresh-context GPT-family fallback (exact model unknown)
provided the NUL finding and verified final 115 text-search/retrieval tests plus fresh imports
and the read-BEGIN mutation. No remaining blocking finding. This is a same-family fallback.
Docs sync was delegated and inspected; the docs worker's untracked example `records.db` was
confirmed as its artifact and removed. No running implementation task remains.
Next: deliver this checkpoint on main and follow CI, then present prepared DF1 role question.

### P16 delivery and next round

Implemented and pushed on `main` as `3b2ba83` (Add store-managed BM25 and SQLite text search).
Observed remote checks: [CI](https://github.com/fkarg/triplum/actions/runs/43051187809)
passed, including tests, typing, lint/format, Cargo and strict MkDocs;
[Docs build and deploy](https://github.com/fkarg/triplum/actions/runs/43051187813) passed.
The temporary PostgreSQL server has been stopped. This records-only checkpoint follows
the verified implementation; no source change.

Next owner round DF1: configure separate batch callables for query/passage roles (session and
independent GPT-family fallback recommendation), pass a role per batch, or use paired methods.
Context/options/falsifications are in the DF question file; owner answer pending.
This question resolves role placement only; numeric/truncation/batching/compatibility guarantees
need later decisions before any new adapter or dense storage implementation.

### DF1 answer, P17 draft and showcase direction (2026-11-27)

Owner answered DF1: one `Embedder` with two batch methods (paired-methods alternative, against
the session and fallback-peer recommendation). Session drafted P17 (`embed_queries`,
`embed_passages`, `dimensions`; symmetric encoders alias one method to the other) in the
embedding spec. Cross-model critique: Codex `gpt-6-luna`, review
`11c95f8fcea740fd91d1d2e5e897451a`; OpenCode failed (missing Artificial Analysis key).
Dispositions are in the spec: three added verifications (DF4/DF5 before DF2; `ty` and
fingerprint check of the alias, observed passing; call-site inventory, observed small).
New questions DF4 (similarity/normalization; session and peer diverge) and DF5 (truncation,
sub-batching; agree) are in the DF question file. P17 awaits owner approval.

Owner direction (same day): rebuild a showcase of triplum capabilities comparable to an external
hybrid-RAG demo (BM25 + dense + fusion, retrieval metrics, cited answers), starting with local
LM Studio/Ollama models. The external repository (anuja2024/NexaGraph-2.0) has no licence, so it
is read-only inspiration; nothing is copied. Observed locally: `lms` lists three embedding models
(nomic-embed-text-v1.5, embeddinggemma-300m, qwen3-embedding-8b) and several chat models
(gemma-4, gpt-oss-20b, qwen3.6); `ollama` is installed with no server running. LM Studio serves
OpenAI-compatible `/v1/embeddings` and `/v1/chat/completions`. Scope and gate handling for the
showcase were put to the owner; see the handoff.
