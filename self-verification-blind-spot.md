---
name: The self-verification blind spot — a system that checks itself by reproduction checks only the part that reproduces
type: concept
tags: [concept, verification, testing, methodology, epistemics, compilers, zebra]
related: [concept_vacuous-instruments, concept_armor-at-the-seams, concept_false-green-taxonomy, concept_building-trustworthy-instruments, project_zebra]
updated: 2026-08-30
---

# The self-verification blind spot

*Captured 2026-08-30 during a Sunday expedition into Zebra's bootstrap round-trip. Two
receipts from the same repo, twenty-four hours apart, turned out to be the same fact
wearing different clothes. The Zebra-specific detail is in
[[fieldnotes_compiler-orbit_2026-08-30]] and BUGS.md 321–323; what is here is the part
that is not about Zebra.*

## The claim

> **A system that verifies itself by reproducing itself verifies only the part of itself
> involved in the reproduction.** Everything else is invisible — not by oversight, and not
> fixable by running the check harder or longer.

The complement is where defects survive, and it survives *indefinitely*, because the
check's own success is what stops anyone looking.

## Why it is structural, not sloppiness

Write the self-check as a map. Let `S` be the system's description of itself, `beta(z)`
the running system built from artifact `z`, and

    PHI(z) = (what beta(z) produces from S)

A bootstrap round-trip asserts `PHI(z) = z` — that `z` is a **fixed point**. Now notice
what happens if `beta(z)` is a *correct* implementation of `S`: `PHI(z)` no longer depends
on `z` at all, because every correct implementation produces the same thing. **PHI is a
constant map on correct systems.**

Three consequences:

1. **Convergence is one step**, from anywhere. The stage count in a bootstrap
   (GCC's stage2-vs-stage3) is not "enough iterations to settle" — it is one probe of a
   map that was already constant. Adding stages buys nothing.
2. **The fixed points are the true one plus every self-reproducing incorrectness.** That
   is the mathematical content of Thompson's trusting-trust attack, stated without the
   attack: a compromised compiler is just a second fixed point of the same map.
3. **A defect outside the reproduction path leaves `PHI` untouched.** The system can be
   broken and still land exactly on its fixed point, because the brokenness never enters
   the quantity being compared.

So the round-trip is not a weak test that could be strengthened. It is a **projection**:
it collapses the system onto one function and compares only that. What it cannot see is
not a gap in coverage; it is the kernel of the projection.

## The generalisation that makes it useful: dogfooding is a fixed-point test

This is the form most people meet without recognising it.

"We use our own tool" is offered as evidence of quality, and it is real evidence — for the
subset of the tool the dogfood happens to exercise. The complement gets **zero** coverage
while *feeling* covered, because the dogfooding argument is stated globally ("we rely on
it every day") and holds only locally.

Two receipts from one repo, one day apart, that turn out to be one phenomenon:

- **The compiler is written in its own language**, so the language is exercised — by the
  compiler's needs. A coverage lint asked which keywords no code anywhere uses. It found
  six. The two *modifiers* among them were `protected` and `internal`, and **both were
  defective** — one a synonym documented with semantics the grammar cannot express, the
  other meaning different things in the two implementations. Two for two, on the first day
  anyone asked.
- **The compiler compiles itself**, so the round-trip proves it works — on the one program
  it compiles. Probing the region outside that program (the command-line surface, the
  subcommands, the failure paths) produced **three defects in about twenty minutes**,
  including a silently-ignored flag that hands you the opposite of the build you asked
  for.

Same shape both times: *the thing that makes the self-check convincing is exactly what
bounds it.*

## How to use it

**Name the reproduction path, then name its complement.** For a compiler: what does
compiling my own source exercise, and what does it not? (Answer: not the CLI, not the
subcommands, not the diagnostics — the source compiles cleanly, so no error path runs —
and not any construct the source does not use.) For a build system that builds itself, an
ORM whose migrations are written in itself, a test framework testing itself: same
question.

**Expect the complement to be big and boring.** Argument parsing, help text, error
messages, the paths taken only when something is wrong. Unglamorous, and the first surface
a stranger touches.

**Do not add stages.** The instinct on discovering the gap is to run the self-check more
thoroughly. It is a projection; more iterations of a constant map return the same
constant. The fix is an *independent* witness — something that exercises the system
differently from how the system exercises itself.

**A directed hunt beats a sweep here.** An undirected "look for problems" pass has no
positive control, so "found nothing" is nearly worthless. Naming the kernel of the
projection gives you a region with a *reason*, and a reason is what makes a null result
mean something.

## What this is not

Not an argument against self-hosting or dogfooding — both are excellent, and the fixed
point being reachable at all is a strong statement about a system. The claim is only about
what the *evidence* covers. A green self-check is a true statement about a proper subset,
routinely read as a statement about the whole.

Nor is it a claim that the complement is *usually* broken. It is a claim that the
complement is **unmeasured**, and that unmeasured regions are where defects accumulate
because nothing evicts them.

## Open

Whether the ratio generalises — five defects from two probes of the complement, in one
repo, over two days — or whether Zebra's complement was unusually neglected because its
self-check is unusually strong. The mechanism does not depend on the ratio; the *urgency*
does.
