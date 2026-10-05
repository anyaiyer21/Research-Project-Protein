# How much stability does a protein recover when it relaxes around a mutation?

A computational biology research project on **T4 lysozyme** — a classic model protein for studying how single amino-acid substitutions affect protein stability.

## The question

Proteins are densely packed molecular machines, and changing a single amino acid can destabilize the entire folded structure. When a mutation deletes part of a buried side chain, how does the lost stability scale with the size of the piece removed?

## The hypothesis

I hypothesize that the destabilization scales with the volume of side-chain atoms removed — but that the energetic cost per cubic angstrom of side-chain volume removed is *smaller* than the cost per cubic angstrom of cavity that actually remains in the folded protein.

The reason is structural relaxation: the protein doesn't simply leave an empty hole where the atoms were. The neighboring atoms shift inward and partially fill the vacated space, recovering some of the lost energy. The open question this project tries to answer is: **how much?**

## Approach

I computationally model single-substitution mutants of T4 lysozyme and compare two quantities for each mutant:

1. **Volume removed** — the volume of side-chain atoms deleted by the substitution.
2. **Cavity remaining** — the volume of the cavity left in the folded protein *after* the surrounding structure relaxes inward.

Comparing the energetic cost per cubic angstrom across these two quantities reveals how much stability the protein "buys back" through relaxation — a basic principle of protein packing, with implications for interpreting disease-causing mutations and for designing stable proteins.

## What's in this repo

- `T4L_week_A.ipynb` — first modeling notebook: project setup and initial mutant calculations.

## Status

🚧 Work in progress — notebooks are added as the project develops.

## Background

T4 lysozyme is one of the most widely studied proteins in structural biology and a standard model system for probing the relationship between protein structure, packing, and stability.
