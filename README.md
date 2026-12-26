# Erdős Problem #598 is independent of ZFC relative to a supercompact cardinal

**Javi Lopez, with Astra (OpenAI Codex) and Claude Opus 5.5 (Anthropic) · 26 December 2026 · version 2.0**

[LaTeX source](paper.tex) · [PDF (CI artifact `paper-pdf`)](https://github.com/Javilop/erdos-598-independence/actions/workflows/build.yml?query=branch%3Amain) · [Formal Conjectures statement](https://github.com/google-deepmind/formal-conjectures/blob/7db2ea3b91bfbd0ab620215163e6c488bbb916d5/FormalConjectures/ErdosProblems/598.lean)

## Main result

Let κ be (2^κ)⁺-supercompact and put m = (2^κ)⁺. Then some inaccessible ρ < κ has this property: after the collapse Col(ω₁, 2^ρ), CH holds, and every colouring of the countable subsets of m with ℵ₂ colours is bounded below ℵ₂ on all countable subsets of some set of size ℵ₂. So `erdos_598` fails at m. An inaccessible (2^κ)⁺-subcompact cardinal also suffices.

**F. Wu** proved the other side ([MathOverflow 511508](https://mathoverflow.net/questions/511508), May 2026): a negative instance implies that 0^♯ exists, so the answer is yes in L. Together, #598 is independent of ZFC relative to a (2^κ)⁺-supercompact cardinal. This holds for the universally quantified form used by Formal Conjectures and by Erdős (1987). A set-theoretic reading of the Lean statement also needs an inaccessible above m, and a supercompact cardinal provides one.

## Honest framing

* **The method is Eskew and Hayut's** ([Trans. Amer. Math. Soc. 370 (2018)](https://doi.org/10.1090/tran/7260); arXiv:1607.04904v5, Lemma 21(1), Claim 18, Theorem 17, Definition 16). Our proof is their Lemma 21(1) run with countable sets in place of finite ones, with all colours below the critical point and without GCH. Experts will see it as a routine adaptation.
* As far as we found, **it is not in print**. So far the hypotheses recorded for the negative side were a huge cardinal (Laver 1982, as reported; Kunen and Laver with Foreman 2002; version 1 of this note) and I1 (Wu; the Erdős Problem a Day working report; Plasma). This note lowers that to the supercompact level. We claim no priority beyond this observation, and none on the method.
* The result needs a large ambient m. It **does not answer Wu's question** about the instance at ℵ₃ (MathOverflow 511508, Question 3).

## Credit

* **Astra (OpenAI Codex)** found the proof idea and wrote the first draft of the supercompact argument.
* **Claude Opus 5.5 (Anthropic)** agents rewrote every step, ran a blind referee pass and set up the CI.
* **Javi Lopez** directed the work.
* **M. Eskew and Y. Hayut** are the source of the reflection method.
* **F. Wu** proved the 0^♯ side.
* **R. Laver**, and **K. Kunen** and Laver with **M. Foreman**, gave the earlier huge-cardinal route, kept in the paper as Theorem C. Foreman's Corollary 63 (2002; author manuscript, pp. 17–18) uses the cardinality reading of the exponent. We know Laver's §4 only second-hand. **P. Komjáth**'s survey [The Erdős–Hajnal problem list](https://doi.org/10.1017/bsl.2025.1) records Laver's relation.

## Status of the checks

* One blind AI referee pass on Astra's draft gave the verdict "correct", with six minor findings. Version 2.0 applies all six; the paper's revision note lists them.
* **No human has verified the mathematics.** Nothing here is formalised in Lean.
* Every step in the paper is labelled: proved here, standard (with a citation), or gap. The gaps concern attribution, citation numbers and an optional ℵ₄ variant. No mathematical step of the main theorems is left open.
* The workflow only compiles the paper. It does not verify the mathematics. It fails on any LaTeX warning or unresolved reference and prints the PDF's SHA-256 in its log.

## Versions

* 2.0 (26 December 2026): the supercompact theorem (Theorems A and A′). The huge-cardinal proof of version 1.1 is kept as Theorem C.
* 1.1 (26 December 2026): the huge-cardinal note, commit `bee175a`.

## Build

`bash checks/build.sh` needs `pdflatex` and `pdftotext`, and writes `build/paper.pdf`. The repository tracks no PDF. Downloading the CI artifact needs a GitHub login.

## License

The text is licensed under [CC BY 4.0](LICENSE).
