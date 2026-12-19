# Gáohǫ:ˀ

An explicit, self-contained multi-agent evolutionary optimization directory that agents can instantiate on demand for different domains. It separates a **domain-agnostic evolutionary core** from **domain-specific adapters** so humans specify the domain contract once and agents build and evolve the rest.

Modeled after [Self-Contained Directory Structure for Deep Learning Models](https://jifengwu2k.github.io/2026/12/08/Self-Contained-Directory-Structure-for-Deep-Learning-Models/). *Gáohǫ:ˀ* is Cayuga for "the act of gathering."

## What is Already Specified

### Definitions

- Each **problem** is a tree of **implementations** that is grown from an existing **baseline implementation**. Each non-baseline implementation has exactly one **parent**, forming an **implementation forest** and making every root-to-node path an auditable **lineage**.
- **Hierarchical ownership and synchronized publication:**
  - Shared among all problems:
    - `AGENTS.md`: high-level instructions for agent sessions
    - `optimize.py`: orchestrator spawning agent sessions
    - `best.csv`: best valid implementations of all problems
    - `parent-child-pairs.csv`: parent -> child pairs of all problems, ranked by some measure of performance gain (e.g., speedup); may be used to mine slow -> fast optimization guidance
    - Other material shared among all problems, e.g., execution infrastructure and measurement tools
  - Shared among all implementations of a problem:
    - `results.csv`: parents and performance metrics of all implementations
    - Other material shared among all implementations of a problem, e.g., shared inputs
  - Private to an implementation of a problem: source artifacts, correctness artifacts, profiling outputs, implementation notes, etc.
  - Agent sessions write only inside their assigned directory (private to an implementation of a problem).
  - The orchestrator mutates shared registries (`results.csv`, `parent-child-pairs.csv`, `best.csv`, etc.) under a lock.
- **Bounded-concurrency agent thread pool:**
  - The orchestrator (`optimize.py`) contains a pool of $n$ threads spawning agent sessions.
  - The orchestrator cycles through models for the agent harness to use, samples a problem and a parent implementation using an exploration-exploitation mixture (exploration factor $ε$-weighted sampling of high-headroom problems and strong parents), allocates an empty directory private to an implementation of a problem, and enqueues a task into the thread pool.
  - The thread receiving the task launches an agent session. The agent session optimizes the parent implementation into a child implementation, verifies correctness, and obtains valid performance measurements.
  - The thread pool continuously refills whenever a task finishes.

### Directory Structure

```text
- <project>/
  - AGENTS.md
  - optimize.py
  - best.csv
  - parent-child-pairs.csv
  - Other material shared among all problems
  - problems/
    - <problem>/
      - results.csv
      - Other material shared among all implementations of a problem
      - implementations/
        - baseline/
        - <implementation>/
          - source artifacts, correctness artifacts, profiling outputs, implementation notes, etc.
```

### `AGENTS.md`

`AGENTS.md` should contain the following:

- Project goal
- Optimization objective
- Definitions
- Directory structure
- Instructions for building, validating, and profiling implementations

### `optimize.py`

`optimize.py` should adhere to the coding guidelines outlined in [Python Coding Guidelines](https://jifengwu2k.github.io/static/coding-guidelines/python/AGENTS.md). It should accept the following command-line arguments:

- List of models for the agent harness to use
- Concurrency $n$
- Exploration factor $ε$

## What Requires Manual Specification

Before using this spec to instantiate a new Gáohǫ:ˀ directory, humans should manually specify:

- Project goal
- Optimization objective
- Implementation format
- Baseline implementations for each problem
- Instructions for building, validating, and profiling implementations
- The agent harness `optimize.py` uses

## Credits and influences

Two recent public works shaped this workspace, and both are credited explicitly.

- **The Markov-chain formalization of builder–reviewer review.** *Humanize: Judgement Engineering for Agentic Coding* (Liu et al., [arXiv:2610.08900](https://arxiv.org/abs/2610.08900), §2.1) models a coding agent's review loop as a joint-sampling Markov chain over repository, plan, and review state: a builder proposes a revision and an independent reviewer decides what survives. The harness mirrors that separation — the actor proposes an idea and the critic assesses it, and no idea is accepted by the actor alone.
- **Nori Jacoby, "Designing Principles for Human-AI Hybrid Collectives."** Jacoby's Cornell Information Science colloquium talk (October 14, 2026) argues that hybrid human–AI collectives can outperform either alone when participants bring different abilities and strategies, and that these dynamics must be tested empirically rather than assumed. The public [talk listing](https://infosci.cornell.edu/events/designing-principles-human-ai-hybrid-collectives) describes the event, and the research it presents appears in *Human-AI Synergy Supports Collective Creative Search* (Li et al., [arXiv:2602.10001](https://arxiv.org/abs/2602.10001)), *The Dynamics of Collective Creativity in Human-AI Hybrid Societies* (Shiiku et al., [arXiv:2502.17962](https://arxiv.org/abs/2502.17962)), and *Why Human Guidance Matters in Collaborative Vibe Coding* (Hu et al., [arXiv:2602.10473](https://arxiv.org/abs/2602.10473)).
