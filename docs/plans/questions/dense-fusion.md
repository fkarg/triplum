# Dense retrieval and fusion

Questions use the `DF` prefix. Process: [questions index](README.md).

## Open

### DF4. Similarity function and normalization

Where similarity semantics live: on the embedder, as a fixed contract (always L2-normalized),
or in vector-index configuration. Models differ: E5/nomic expect cosine; some MS MARCO models
were trained for dot product; Sentence Transformers records `similarity_fn_name` per model.

- Session (recorded before the peer): the embedder exposes a `similarity` attribute
  (`"cosine"` or `"dot"`) and the vector index reads it; adapters do not silently normalize.
- Independent peer (Codex `gpt-6-luna`, review `11c95f8fcea740fd91d1d2e5e897451a`): the metric
  belongs in vector-index configuration; the embedder returns raw output unless its model
  requires normalization. **Divergence:** the session puts the metric with the model that
  determines it; the peer puts it with the operation that uses it. Peer attempts: model-specific
  similarity and normalization (handled at the search boundary in its view).
- Owner answer pending.

### DF5. Truncation, sub-batching and batch independence

- Session (recorded before the peer): adapters own model-specific truncation and sub-batching
  against provider limits; truncation behavior is configuration (enters identity). Promise
  per-input results independent of other batch members up to numerical tolerance, not bitwise.
- Independent peer (same review): the same split of responsibilities; leaves the tolerance open
  until a model/provider is chosen. Peer attempts: provider sub-batching changing numerics.
  No divergence beyond when to fix the tolerance.
- Owner answer pending.

### DF2. Vector storage and search

No vector index or store capability exists. Needs Viewer-aware pre-filtering like the text index.

### DF3. Fusion

Fusion of several retrievers' rankings (RRF, weighted) as a block over retrieval hits.

## Answered

### DF1. Real embedder and query/passage encoding

`ZeroEmbedder` is a placeholder; `Embedder` has no query/passage distinction, and similarity,
normalization, truncation and batching semantics are open (see the embedding spec).

First decision, prepared after P16: **where query/passage purpose belongs**. Real adapters may
select prompts or model routes, not just prepend strings. Sources: [Sentence Transformers](https://www.sbert.net/examples/sentence_transformer/applications/semantic-search/README.html),
[the E5 author's model card](https://huggingface.co/intfloat/e5-small-v2).

- Session: configure separate query and passage callables, both fitting the existing batch
  `Embedder` shape; symmetric models may use the same callable. Resources can be shared.
  Keeps consumers small and configuration in construction. Risk: callers can pair incompatible
  encoders; equal dimensions do not establish compatibility.
- Alternatives: one callable with a role per batch (one resource, but repeats role at every call);
  one object with query/document methods (discoverable pair, but a larger interface).
- Independent peer: fresh-context GPT-family fallback, exact serving model unavailable. Host
  Claude Opus 5.5 was unavailable after revoked OAuth; this is not cross-model review. Peer
  independently recommends configured callables. Attacks: distinct model routes, symmetric
  encoders, double-loading a model, incompatible pairs, future entity similarity. Prefix-only
  caller preprocessing fails the route case; a paired-method object reduces pairing accidents
  but cannot itself guarantee vector compatibility.
- Disposition: **added verification**: a future adapter must demonstrate resource sharing;
  compatibility remains explicitly unresolved before promising reusable persisted vectors.
  No replacement interface or implementation approved. Numeric/truncation/batching questions
  remain for subsequent decisions. 
- **Owner answer (2026-11-27):** one interface with two encoding functions. Naive encoders
  implement both (nearly) identically; models and providers that support roles use the extra
  options fully. Implementations that do not follow the interface have other problems; there will
  be separate implementations for several models and providers. This chooses the paired-methods
  alternative, **against** the session's and the fallback peer's recommendation (configured
  callables). Draft declaration: P17 in the [embedding spec](../../specs/embedding.md).
- Derived: the incompatible-pairing risk is resolved by construction (one object produces both
  roles). The steps rule "abstract `__call__`" gets a named exception for `Embedder`, pending P17
  approval. Numeric/truncation/batching questions continue as DF4 and DF5.
