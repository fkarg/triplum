# Embedding: open interface discussion

**Status:** P17 below is a draft declaration under owner review. The current `Embedder`/`ZeroEmbedder`
contract is [documented separately](../concepts/embedding.md) and stays in force until P17 is
approved. The rest of this page records open advanced-interface questions.

## P17 draft: query and passage methods (proposal, not approved)

Owner decision DF1 ([question](../plans/questions/dense-fusion.md#df1-real-embedder-and-querypassage-encoding)):
one embedder object exposes two encoding methods. Naive encoders implement them identically or
nearly so; models and providers that distinguish the roles use the difference fully. Different
implementations cover different models and providers. Pairing is guaranteed by construction:
query and passage vectors that one object produces are meant to be compared with each other.

```python
type Vectors = NDArray[np.float32]
"""Embeddings of a batch of texts: shape `(len(texts), dimensions)`, one row per text."""


class Embedder(Protocol):
    """Encode queries and passages into vectors that can be compared with each other."""

    dimensions: int

    @abstractmethod
    def embed_queries(self, texts: list[str], /) -> Vectors:
        """Encode search queries."""

    @abstractmethod
    def embed_passages(self, texts: list[str], /) -> Vectors:
        """Encode passages (chunk texts) to be searched."""


class ZeroEmbedder(Embedder, FingerprintedComputationMixin):
    """Return all-zero vectors. This is a placeholder for an embedding model."""

    def __init__(self, dimensions: int = 1536) -> None:
        self.dimensions = dimensions

    def fingerprint_config(self) -> dict[str, object]:
        return {"dimensions": self.dimensions}

    def embed_passages(self, texts: list[str], /) -> Vectors:
        return np.zeros((len(texts), self.dimensions), dtype=np.float32)

    embed_queries = embed_passages
```

**Purpose.** Indexing encodes passages; retrieval encodes queries with the same object.

**Inputs.** One batch of strings per call. A retriever encoding one query passes a one-element
list. Forming batches stays the pipeline's job.

**Outputs and guarantees.**

- A `float32` NumPy matrix of shape `(len(texts), dimensions)`; row `i` belongs
  to `texts[i]`. An empty batch returns shape `(0, dimensions)`.
- `dimensions` is known without running the model and is the same for both methods.
- Vectors from `embed_queries` and `embed_passages` of the same object are comparable; vectors
  from different objects carry no such promise.
- A symmetric (naive) encoder may bind one method to the other, as `ZeroEmbedder` does.

**Example.**

```python
embed = ZeroEmbedder(dimensions=4)
passages = embed.embed_passages(["Returns are accepted within 30 days.", "Refunds take 5 days."])
query = embed.embed_queries(["How long do refunds take?"])
print(passages.shape, query.shape)  # (2, 4) (1, 4)
```

**Not guaranteed yet** (follow-up questions DF4, DF5): similarity function and normalization,
truncation of long inputs, batch-composition independence, non-finite or zero vectors, and the
identity needed to reuse persisted vectors.

**Consequences if approved.**

- `__call__` is removed from `Embedder`; `ZeroEmbedder`, tests, the concept page and
  `examples/` callers move to the methods. No compatibility alias.
- AGENTS.md says steps use an abstract `__call__` and that embedding takes a batch. Embedding
  becomes the named exception (two batch methods); the AGENTS.md line changes with the contract.
- External embedders (for example LangChain's `embed_documents`/`embed_query`) need a small
  adapter because of names, list outputs and single-query input; they no longer fit structurally.

**Open tradeoffs in this draft.**

- Method names: `embed_passages` rather than LangChain's `embed_documents`, because "document"
  means a Source here and embedders see chunk texts.
- Batch query method rather than `embed_query(text) -> vector`: uniform shapes and batched
  benchmark queries, at the cost of `[query]` wrapping in a retriever.

### P17 independent critique

Codex `gpt-6-luna` via host `peer-review --mode design` (review `11c95f8fcea740fd91d1d2e5e897451a`).
The OpenCode peer failed (missing Artificial Analysis key). The Codex peer stated it could not
inspect the fingerprint module or run `ty`, so its code-level claims were checked by the session.

- Open guarantees block safe vector comparison (peer: must). **Added verification:** DF4 and DF5
  must be decided before any vector index (DF2) is implemented; P17 itself fixes only roles,
  shape, order and dtype.
- Alias `embed_queries = embed_passages` under `ty` and `FingerprintedComputationMixin`
  (peer: unverified). **Added verification, observed:** `ty check` passes on the exact
  declaration including a Protocol-typed call; fingerprints are equal for equal dimensions and
  differ otherwise.
- Migration from `__call__` (peer: inventory call sites). **Added verification, observed:**
  one call in `tests/test_steps.py`; `tests/test_fingerprint.py` only constructs one; the
  concept page and the decisions table describe `__call__`. No pipeline or example calls an
  embedder.
- DF4/DF5 independent answers and their divergence are recorded in the
  [question file](../plans/questions/dense-fusion.md#df4-similarity-function-and-normalization).
- Peer attempted falsifications: different signatures or behavior through the alias; conflicts
  with Protocol inheritance or the mixin; index-owned similarity versus model-required
  normalization; batch independence under provider sub-batching.

## Scope

The one-vector-per-chunk requirement and source/enrichment boundary are recorded in
[the indexing draft](indexing.md). Basic preparation currently passes a chunk's text through
`EmbeddingText`; richer preparation may render several strings into one input. Combining
intermediate embeddings remains an alternative, not an approved design.

## Two boundaries to keep distinct

- **Text encoding:** send strings to an embedding model and receive vectors. A small interface
  here can support familiar model adapters.
- **Chunk embedding:** use source text, context and selected enrichments to produce a chunk's
  vector. Advanced methods may require document context before forming individual chunk vectors.

These describe responsibilities, not two approved interfaces. A simple pipeline can directly use
text encoding. We should not force every advanced technique through isolated chunk strings.
Explicit document context is also different from the unrelated items grouped in an execution batch.

## Decisions for the embedding review

| Question | Options still open |
| --- | --- |
| How do several strings produce one vector? | Render one model input; combine intermediate representations; model-specific contextual encoding |
| Which purposes does the text interface cover? | Query/passage retrieval initially; symmetric entity similarity as well |
| Do signatures match LangChain? | Its query/document methods and list outputs; our own batch/array interface with conversion |
| What output do consumers receive? | Dense vectors initially; any later sparse or multiple-vector output needs an explicit consumer contract |

The exact declaration must then specify ordering, dimensions, similarity comparison,
normalization, empty inputs, finite/zero-vector handling, truncation and batching guarantees.
Configuration identity can be reviewed separately, but caching or persisted-vector compatibility
cannot be promised without it. This is a review checklist, not a requirement for new metadata
classes or additional methods.

## Independent critique

Claude Opus 5.5 (`claude-opus-5-5`) reviewed the initial embedding/reranking proposal via host
`peer-review --mode design`. Neither replacement interface is approved.

**Impact: changed the draft requirements.** Opus identified missing similarity semantics and
batch-independence guarantees, plus unspecified non-finite/zero-vector handling and truncation.
Those questions remain on the checklist above.

Opus checked surviving storage schemas and deleted adapter/cache code in Git history to challenge
float32, dimension metadata and identity deferral. It did not run real models or verify numerical
batch drift. Its claim that public dimension metadata cannot be removed is not accepted as settled:
the old store's needs do not determine the new interface; dimensions can also come from outputs.
This review does not approve the eventual declaration or the subsequent editorial changes here.

External comparisons, not adopted APIs:

- [Sentence Transformers](https://sbert.net/docs/package_reference/sentence_transformer/model.html)
  supports distinct query/document encoding and configurable output behavior.
- [LangChain's embedding interface](https://reference.langchain.com/python/langchain-core/embeddings/embeddings/Embeddings)
  does not require dimension metadata. Matching its signatures remains an open compatibility choice.
