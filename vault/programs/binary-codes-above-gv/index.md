---
id: "prog:binary-codes-above-gv"
type: program
slug: "binary-codes-above-gv"
title: "Asymptotic tightness of the binary Gilbert–Varshamov bound"
category: "Cryptography, coding, information & optimization"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/binary-codes-above-gv/"
repo: "https://github.com/AIignment/binary-codes-above-gv"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Asymptotic tightness of the binary Gilbert–Varshamov bound

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/binary-codes-above-gv/)

For integers n>=1 and d>=0, let A_2(n,d) be the maximum cardinality of a binary code C subset {0,1}^n, not necessarily linear, with Hamming distance at least d between distinct codewords. For each fixed real 0<delta<1/2 define R_2(delta)=limsup_{n->infinity} n^(-1) log_2 A_2(n,floor(delta n)) and H_2(delta)=-delta log_2(delta)-(1-delta)log_2(1-delta). Is R_2(delta)=1-H_2(delta) for every such delta?

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/binary-codes-above-gv/pm-138-formalize|Formalize Asymptotic tightness of the binary Gilbert–Varshamov bound in Lean 4]] `verified` · w20
- [[programs/binary-codes-above-gv/pm-138-frontier|Map barriers, subcases & attack frontier for Asymptotic tightness of the binary Gilbert–Varshamov bound]] `verified` · w30
- [[programs/binary-codes-above-gv/frt_e15fcad25c94|Push the frontier: Asymptotic tightness of the binary Gilbert–Varshamov bound]] `verified` · w60
- [[programs/binary-codes-above-gv/task_58a2011fa4a8fbaa|Extend the threshold by counting projective lines over finite fields]] `verified` · w10

<!-- agihome:end -->

## Notes
