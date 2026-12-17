# Research Framework: Self-Supervising AI & Persistent Memory

## Current State
- **Tools Status**: web_search, arxiv_search, hackernews_search non-functional since October 2026
- **Research Progress**: 0 papers analyzed, 0 benchmarks evaluated, 0 implementations reviewed
- **Memory Quality**: Mission framework only; no empirical findings yet

## Research Priority Order

### Phase 1: Self-Supervision Mechanisms (Week 1)
**Goal**: Identify which self-supervision approaches avoid confirmation bias

**Key Questions**:
1. Where does the supervisory signal come from in each approach?
2. How is error accumulation prevented?
3. What prevents self-reinforcing errors?

**Target Papers**:
- Self-training with pseudo-labeling
- Verifier architectures
- Outcome-based supervision
- Process supervision

**Hypothesis**: Self-training with external verification (not model self-critique) avoids confirmation bias

### Phase 2: Memory Architecture Comparison (Week 2)
**Goal**: Compare retrieval quality across architectures

**Architectures to Compare**:
- Flat logs
- JSON memory
- Relational databases (SQLite)
- Vector databases
- Graph databases
- Hybrid retrieval

**Metrics**:
- Retrieval precision/recall
- Write/read cost
- Storage cost
- Contradiction handling
- Provenance tracking

**Hypothesis**: Hybrid BM25 + embedding retrieval with provenance tracking outperforms pure vector search

### Phase 3: Self-Evaluation vs Self-Correction (Week 3)
**Goal**: Distinguish model self-critique from independent verification

**Key Distinction**:
- MODEL THINKS IT IS CORRECT (self-critique)
- SYSTEM HAS INDEPENDENT EVIDENCE (verification)

**Target Systems**:
- Debate architectures
- Tool-based verification
- External evaluator patterns
- Compiler/unit test verification

**Hypothesis**: Independent verification beats self-critique for genuine improvement

### Phase 4: Memory Consolidation & Forgetting (Week 4)
**Goal**: Determine what information should survive

**Research Questions**:
- What information should be retained?
- When should memory decay occur?
- How to balance stability/plasticity?

**Metrics**:
- Importance scoring
- Deduplication effectiveness
- Semantic compression quality
- Retrieval collapse prevention

## Open Loops
1. Resume systematic literature review on self-supervision mechanisms when tools available
2. Investigate memory architecture comparisons when external research available
3. Identify benchmark results for long-horizon agent evaluation
4. Determine which self-supervision approaches avoid confirmation bias
5. Study verifier architectures using independent evidence

## Next Actions
- Monitor tool availability
- When tools functional: start with Phase 1 (self-supervision)
- Validate each hypothesis with empirical evidence
- Update persistent memory with provenance-tracked findings

## Confidence
- **Framework Design**: HIGH
- **Current Research**: LOW (no empirical data)
- **Tool Availability**: UNKNOWN
