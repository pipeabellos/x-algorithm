# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build and Test Commands

### Phoenix (Python ML Component)

```bash
# Install dependencies (requires uv package manager)
cd phoenix && uv sync

# Run the ranking model demo
uv run run_ranker.py

# Run the retrieval model demo
uv run run_retrieval.py

# Run tests
uv run pytest test_recsys_model.py test_recsys_retrieval_model.py

# Run a single test file
uv run pytest test_recsys_model.py

# Run a specific test
uv run pytest test_recsys_model.py::TestMakeRecsysAttnMask::test_output_shape

# Type checking
uv run pyright
```

### Rust Components (HomeMixer, Thunder, CandidatePipeline)

The Rust components use internal xAI build infrastructure. Cargo.toml files are excluded from the open source release.

## Architecture Overview

This is X's For You feed recommendation algorithm - a hybrid Rust/Python system that retrieves, ranks, and filters posts.

### Four Main Components

1. **home-mixer/** (Rust) - Orchestration layer that assembles the For You feed via gRPC service `ScoredPostsService`

2. **thunder/** (Rust) - In-memory post store with Kafka integration for real-time updates. Serves in-network posts (from followed accounts) with sub-millisecond lookups

3. **phoenix/** (Python/JAX) - ML component with two functions:
   - **Retrieval**: Two-tower model that encodes users/posts into embeddings for similarity search
   - **Ranking**: Grok-based transformer that predicts engagement probabilities

4. **candidate-pipeline/** (Rust) - Reusable trait-based framework defining: `Source`, `Hydrator`, `Filter`, `Scorer`, `Selector`, `SideEffect`

### Pipeline Flow

```
Request → Query Hydration → Sources (Thunder + Phoenix Retrieval) →
Hydration → Pre-Filters → Scoring → Selection → Post-Filters → Response
```

### Scoring System

Phoenix predicts probabilities for 14+ engagement types (favorite, reply, repost, share, click, dwell, follow_author, not_interested, block, mute, report). The WeightedScorer combines these:

```
Final Score = Σ (weight × P(action))
```

Positive actions boost score; negative actions (block/mute/report) decrease it. AuthorDiversityScorer then attenuates repeated authors.

### Key Design Decisions

- **No hand-engineered features** - Pure ML-driven ranking via transformer
- **Candidate isolation** - In attention, candidates only see user context (not each other), making scores cacheable
- **Hash-based embeddings** - Multiple hash functions per entity for robust lookup
- **Multi-action prediction** - Single model predicts all engagement types simultaneously

### Important Files

- `phoenix/grok.py` - Transformer implementation with candidate isolation attention mask (lines 39-72)
- `phoenix/recsys_model.py` - Ranking model that outputs engagement logits
- `phoenix/recsys_retrieval_model.py` - Two-tower retrieval model
- `home-mixer/scorers/weighted_scorer.rs` - Combines ML predictions into final score
- `home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs` - Main pipeline orchestration
- `candidate-pipeline/candidate_pipeline.rs` - Abstract pipeline framework

### Excluded Files

The `params` module (containing scoring weights) and `clients` module are excluded from the open source release for security reasons.
