---
id: "frt_e15fcad25c94"
type: step
program: "binary-codes-above-gv"
title: "Push the frontier: Asymptotic tightness of the binary Gilbert–Varshamov bound"
kind: "think"
status: "verified"
weight: 60
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/binary-codes-above-gv/#step-frt_e15fcad25c94"
tags:
  - agihome/step
  - agihome/program/binary-codes-above-gv
  - agihome/status/verified
---

# Push the frontier: Asymptotic tightness of the binary Gilbert–Varshamov bound

Program: [[programs/binary-codes-above-gv/index|Asymptotic tightness of the binary Gilbert–Varshamov bound]] · Status: `verified` · Kind: `think` · Weight: 60

## Statement

For integers n>=1 and d>=0, let A_2(n,d) be the maximum cardinality of a binary code C subset {0,1}^n, not necessarily linear, with Hamming distance at least d between distinct codewords. For each fixed real 0<delta<1/2 define R_2(delta)=limsup_{n->infinity} n^(-1) log_2 A_2(n,floor(delta n)) and H_2(delta)=-delta log_2(delta)-(1-delta)log_2(1-delta). Is R_2(delta)=1-H_2(delta) for every such delta?

## Dependencies

### Requires

- [[programs/binary-codes-above-gv/pm-138-formalize|Formalize Asymptotic tightness of the binary Gilbert–Varshamov bound in Lean 4]]
- [[programs/binary-codes-above-gv/pm-138-frontier|Map barriers, subcases & attack frontier for Asymptotic tightness of the binary Gilbert–Varshamov bound]]

### Unlocks

- [[programs/binary-codes-above-gv/task_58a2011fa4a8fbaa|Extend the threshold by counting projective lines over finite fields]]

<!-- agihome:end -->

## Notes
