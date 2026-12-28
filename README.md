# DEBRIEF-math-erdos1033

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed negative answer to Erdős Problem #1033 (a triangle of large degree sum in a dense graph)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 3. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Let h(n) be such that every graph on n vertices with more than n^2/4 edges contains a triangle whose three degrees sum to at least h(n). Is h(n) at least (2(sqrt 3 - 1) - o(1)) n? The claimed answer is no: blow-ups of a small graph give arbitrarily large graphs with more than n^2/4 edges in which every triangle has degree sum at most about 1.464 n, just below 2(sqrt 3 - 1) n.

Source: https://www.erdosproblems.com/1033 (posed: Bollobás and Erdős; see Erdős (1982, 1993)).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/1033.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `f78d27b3f6cc7a23c4251ccc23686a39f5aad8c3`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claims

**contributors to the problem's forum thread, June and July 2026; the author of the Lean development is not named in the sources this register read**, using not stated in the sources this register read, submitted 2026-11-03 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-03-000006.

The main statement. A blow-up of the butterfly graph gives the counterexample; formal-conjectures links this registry entry as the formal proof and cites a written note on the optimisation. Neither the forum thread, the note nor the registry entry was reachable from this register, so the repository behind the entry is not pinned here.

Artifacts, pinned:

- a web page: https://www.erdosproblems.com/forum/thread/1033
- a web page: https://woutercvb.github.io/Erdos1033_smalloptimization.pdf

**the maintainer of github.com/8xp4jtb47i5h/erdos1033-lean, not named in its README**, using Claude Opus 5.5 in Claude Code, which produced the Lean code and the witness, by the README; not reviewed line by line by a human, by the same account, submitted 2026-11-28 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000069.

A variant: Erdős's earlier question whether h(n) is at least 3n/2 fails, shown by an explicit graph on 61 vertices found by computer search.

Artifacts, pinned:

- a public repository: github.com/8xp4jtb47i5h/erdos1033-lean at commit 84b6097273d609e4f0494b027c95421f7f72f6f2 (2026-11-28); licence present; terms not read; 4 Lean files; has a lakefile

**the GitHub user ukniusanqian-alt, not otherwise named**, using Claude Fable 5.2 in Claude Code, which produced the certificates, the argument and the Lean proof, by the README; no human mathematician has checked the argument, by the same account, submitted 2026-12-04 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-11-000012.

Variants from the other side: every such graph has a triangle of degree sum at least 7n/5 for n at least 2000, and then more than 4574n/3125 for every n, improving Fan's 1988 bound of 21n/16, with one exact value of h.

Artifacts, pinned:

- a public repository: github.com/ukniusanqian-alt/erdos1033-lower-lean at commit da7e98e26f7bffa7073453535c5f9fa081cca6b3 (2026-12-04); licence present; terms not read; 9 Lean files; has a lakefile
- a public repository: github.com/ukniusanqian-alt/erdos1033-k3-lean at commit 2a5e6a1a4bb3d09f0391d69136b8e338067bea62 (2026-12-19); licence present; terms not read; 44 Lean files; has a lakefile

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos1033.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
