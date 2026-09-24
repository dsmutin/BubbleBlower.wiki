# BubbleBlower🫧 <img src="BubbleBlower.png" align="right" width="150" alt="BubbleBlower logo">

Iterative debubbling of totally coloured assembly graphs.

Strain variation and sequencing error both appear as bubbles. BubbleBlower classifies those bubbles on a graph whose nodes and links already carry taxon colours, then applies a reversible edit only when a colour-aware global score rises. True strain branches are kept.

Repository: https://github.com/dsmutin/BubbleBlower

Version: repository file `VERSION`.

## How it works

```
coloured CDBG → detect bubbles → classify (no edit)
                     ↓
              greedy / beam / MCMC
                     ↓
    resolved CDBG + bubble_results.tsv + edit_history.tsv + state_scores.tsv
```

1. Load a MetaMetro CDBG, or the built-in two-taxon strain bubble.
2. Detect bubbles between a shared source and sink.
3. Classify each bubble as sequencing error, strain variation, or other. The classifier does not edit the graph.
4. Search pops, splits, and same-colour merges. An edit is kept only when the score rises.
5. Write the resolved graph and the three tables above.

Graph-only modes `kmer_divergence` and `colour_topology` decide pop, retain, or split from sequence and colour features. They do not read ground-truth labels.

The primary quality metric is AMBER F1, the harmonic mean of purity and completeness.

## Pages

- [Contracts](Contracts)
- [Testing](Testing)
