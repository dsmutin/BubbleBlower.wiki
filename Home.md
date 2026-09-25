# BubbleBlower🫧 <img src="BubbleBlower.png" align="right" width="150" alt="BubbleBlower logo">

Iterative debubbling of a MetaMetro ToCUMG (totally coloured universal metagenomic graph).

The graph is an input. BubbleBlower adopts a ToCUMG from `cfa_to_cdbg` or `load_cdbg`, or binds a coloured graph tensor to that same ToCUMG. It does not assemble unitigs. GFA and MEGAHIT FASTG enter through MetaMetro `gfa_to_cfa` and `fastg_to_cfa`.

Strain variation and sequencing error both appear as bubbles. A colour-aware score keeps an edit only when that score rises.

Repository: https://github.com/dsmutin/BubbleBlower

Version: repository file `VERSION`.

## How it works

```
ToCUMG or CGT bound to that ToCUMG
        ↓
  detect bubbles → Bayesian posterior (no edit)
        ↓
  greedy / beam / MCMC
        ↓
resolved ToCUMG + bubble_results.tsv + edit_history.tsv + state_scores.tsv
```

1. Load a ToCUMG, or the built-in strain bubble. That bubble is a CFA compacted by MetaMetro.
2. Detect bubbles between a shared source and sink.
3. Classify each bubble. `coverage` is a Poisson posterior (`coverage-poisson-1`). `multimodal` adds colour equality, long-read linkage, and k-mer support. Neither posterior edits the graph.
4. Search pops, splits, and same-colour merges. An edit is kept only when the score rises. Search is greedy, beam, or MCMC.
5. Write the resolved ToCUMG and the three tables above.

`kmer_divergence` and `colour_topology` are fixed thresholds. They label a simple bubble as error, variation, or multi, then pop, retain, or split.

## Not in the code

- An iteration is not yet "merge two nodes and union their colours" or "split one node and partition its colour". Adjacent merge requires equal colours. A split copies the full colour set onto every piece.
- There is no binary 0/1 colour mask and no gradual colour weight in `[0, 1]`.
- Nothing chooses merge versus split. The Bayesian posteriors reweight a pop. The two debubblers are thresholds, not a trained model.
- The MetaMetro NumPy GCN and the PyTorch Geometric GCN are not called.
- Those two edits are not compared with assembler bubble removal on AMBER F1, contig F1, misassemblies, mismatches, N50, and runtime.
- The 50-bubble AMBER F1 run uses CFA fixture labels, not the taxid assigned to each read before metagenome generation.
- Accepted edits allocate unitig records on the ToCUMG. They do not use MetaMetro `EditProposal`.

## Pages

- [Contracts](Contracts)
- [Testing](Testing)
