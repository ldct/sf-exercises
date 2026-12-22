# Software Foundations in Lean: my exercise solutions

My work through the exercises of [Software Foundations in Lean](https://github.com/plclub/sf-in-lean).

Each folder is a standalone Lean project with the student version of one volume
(generated from sf-in-lean at commit `a911f31`). Open a folder (e.g. `code lf`)
in VS Code with the Lean 4 extension, or run `lake build` inside it.

## Reading order

Work through the volumes in order (LF, then HL, then TS), and the chapters in
each volume in the order below, which is the book's order. The last column is
the number of `sorry`s to fill in.

### 1. Logical Foundations (`lf/`)

| # | File | Chapter | `sorry`s |
|---|------|---------|---------:|
| 0 | [`lf/LF/Preface.lean`](lf/LF/Preface.lean) | Preface | 0 |
| 1 | [`lf/LF/Basics.lean`](lf/LF/Basics.lean) | Functional Programming in Lean | 94 |
| 2 | [`lf/LF/Induction.lean`](lf/LF/Induction.lean) | Proof by Induction | 38 |
| 3 | [`lf/LF/UsingLean.lean`](lf/LF/UsingLean.lean) | Using the Full Power of a Proof Assistant | 7 |
| 4 | [`lf/LF/Lists.lean`](lf/LF/Lists.lean) | Working with Structured Data | 86 |
| 5 | [`lf/LF/Poly.lean`](lf/LF/Poly.lean) | Polymorphism and Higher-Order Functions | 46 |
| 6 | [`lf/LF/Tactics.lean`](lf/LF/Tactics.lean) | More Basic Tactics | 32 |
| 7 | [`lf/LF/Logic.lean`](lf/LF/Logic.lean) | Logic in Lean | 60 |
| 8 | [`lf/LF/IndProp.lean`](lf/LF/IndProp.lean) | Inductively Defined Propositions | 53 |
| 9 | [`lf/LF/ProofObjects.lean`](lf/LF/ProofObjects.lean) | The Curry-Howard Correspondence | 30 |
| 10 | [`lf/LF/Automation.lean`](lf/LF/Automation.lean) | More Automation | 23 |
| 11 | [`lf/LF/Typeclasses.lean`](lf/LF/Typeclasses.lean) | Typeclasses | 25 |
| 12 | [`lf/LF/Postscript.lean`](lf/LF/Postscript.lean) | Postscript | 0 |

### 2. Hoare Logic (`hl/`)

| # | File | Chapter | `sorry`s |
|---|------|---------|---------:|
| 0 | [`hl/HL/Preface.lean`](hl/HL/Preface.lean) | Preface | 0 |
| 1 | [`hl/HL/Slang.lean`](hl/HL/Slang.lean) | Arithmetic and Boolean Expressions | 5 |
| 2 | [`hl/HL/Imp.lean`](hl/HL/Imp.lean) | Simple Imperative Programs | 24 |
| 3 | [`hl/HL/Equiv.lean`](hl/HL/Equiv.lean) | Program Equivalence | 39 |
| 4 | [`hl/HL/Hoare.lean`](hl/HL/Hoare.lean) | Hoare Logic, Part I | 25 |
| 5 | [`hl/HL/Hoare2.lean`](hl/HL/Hoare2.lean) | Hoare Logic, Part II | 95 |

### 3. Type Systems (`ts/`)

| # | File | Chapter | `sorry`s |
|---|------|---------|---------:|
| 0 | [`ts/TS/Preface.lean`](ts/TS/Preface.lean) | Preface | 0 |
| 1 | [`ts/TS/Slang.lean`](ts/TS/Slang.lean) | Arithmetic and Boolean Expressions (same as `hl/HL/Slang.lean`) | 5 |
| 2 | [`ts/TS/Smallstep.lean`](ts/TS/Smallstep.lean) | Small-step Operational Semantics | 23 |
| 3 | [`ts/TS/Types.lean`](ts/TS/Types.lean) | Type Systems | 9 |
| 4 | [`ts/TS/Stlc.lean`](ts/TS/Stlc.lean) | The Simply Typed Lambda-Calculus | 6 |
| 5 | [`ts/TS/StlcProp.lean`](ts/TS/StlcProp.lean) | Properties of STLC | 18 |
| 6 | [`ts/TS/MoreStlc.lean`](ts/TS/MoreStlc.lean) | More on the Simply Typed Lambda-Calculus | 33 |
| 7 | [`ts/TS/Sub.lean`](ts/TS/Sub.lean) | Subtyping | 38 |
| 8 | [`ts/TS/References.lean`](ts/TS/References.lean) | Typing Mutable References | 5 |

## Files that aren't chapters

These are support code imported by the chapters; there is nothing to do in them.

- `lf/LF/CustomTactics.lean`: the `inversion` tactic and friends (its few
  `sorry`s are tests of the tactic, not exercises)
- `ts/TS/AttributeDecls.lean`, `ts/TS/StlcCommon.lean`: shared definitions for TS
- `*/SFLCompat/`: compatibility shims for the book's Lean dialect
- `hl/LF/`, `ts/LF/`: copies of `CustomTactics.lean` and `Typeclasses.lean`
  from LF, which the later volumes import. Do the Typeclasses exercises in
  `lf/` and leave these copies alone.

## License

The book material is © The Software Foundations in Lean contributors, licensed
under Apache-2.0 (see `LICENSE` and `NOTICE`).
