# Erdős Problem #598 is independent of ZFC relative to a huge cardinal

**Javi Lopez, with Claude Opus 5.5 (Anthropic) · 26 December 2026 · version 1.1**

[LaTeX source](paper.tex) · [PDF (CI artifact `paper-pdf`)](https://github.com/Javilop/erdos-598-independence/actions/workflows/build.yml?query=branch%3Amain) · [Formal Conjectures statement](https://github.com/google-deepmind/formal-conjectures/blob/7db2ea3b91bfbd0ab620215163e6c488bbb916d5/FormalConjectures/ErdosProblems/598.lean)

## Credit first

This note claims **no new theorem**. The key ideas belong to others:

* **The huge-cardinal side** goes back to **R. Laver** (1982, §4). As reported, his §4 gives, from a huge cardinal, a model of ℵ₃ → [ℵ₂]^ℵ₀ with ℵ₂ colours and at most ℵ₁ of them on some set of size ℵ₂ (the reading of the exponent is the open point below). The relation is recorded in **P. Komjáth**'s survey [The Erdős–Hajnal problem list](https://doi.org/10.1017/bsl.2025.1) (Bull. Symb. Logic, 2025). We know Laver's statement only second-hand.
* A second route to the same side combines the **Kunen–Laver** model of (ω₃, ω₂) ↠ (ω₂, ω₁) with **M. Foreman**'s theorem (2002) that, under CH, this Chang property is equivalent to ω₃ → [ω₂]^ω with ω₂ colours. Both are restated in Foreman's open-access survey ([Bull. Symb. Logic 21 (2015)](https://doi.org/10.1017/bsl.2015.19), Theorems 1.6 and 1.8).
* **The positive side** is **F. Wu**'s ([MathOverflow 511508](https://mathoverflow.net/questions/511508), May 2026): a negative instance implies that 0^♯ exists, so the answer is yes in L.

Wu left open whether Laver's exponent counts subsets of **size** ℵ₀, which is what #598 needs, or subsets of **order type** ω. The same question applies to Foreman's exponent. We could not read Laver's paper, Foreman's 2002 paper or his Handbook chapter.

## What the note does

It gives a complete, self-contained proof of the huge-cardinal side in the size reading, in the form the formal statement `erdos_598` needs. Assume κ is huge with target λ, and force with the Lévy collapse Coll(ω₁, <κ). Then CH holds, κ = ℵ₂ = 𝔠⁺, and every colouring of the countable subsets of λ with ℵ₂ colours uses at most ℵ₁ colours on the countable subsets of some set of size ℵ₂. So `erdos_598` fails at m = λ.

Together with Wu's theorem, this makes #598, read with "for every infinite m" as in Formal Conjectures and in Erdős (1987), independent of ZFC relative to a huge cardinal. The Erdős Problem a Day working report (28 July 2026) and Plasma record I1 for the negative side. The report names an argument "from assumptions below I1" as the missing piece, and a huge cardinal is below I1. That improvement is a matter of record, not of new mathematics.

The lift needs no master condition. Each step is labelled as proved here, as a standard fact with a citation, or as a gap; the paper lists its gaps, which are only about attribution and citation numbers.

## Status of the checks

* One hostile AI referee pass found no mathematical error and nine minor issues. Version 1.1 fixes all nine; the paper's revision note lists them.
* **No human referee has checked this note.** Nothing here is formalised in Lean.
* The workflow only compiles the paper. It does not verify the mathematics. It fails on any LaTeX warning or unresolved reference and prints the PDF's SHA-256 in its log.

## Build

`bash checks/build.sh` needs `pdflatex` and `pdftotext`, and writes `build/paper.pdf`. The repository tracks no PDF. Downloading the CI artifact needs a GitHub login.

## License

The text is licensed under [CC BY 4.0](LICENSE).
