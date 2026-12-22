<p align="center"><img src="https://raw.githubusercontent.com/bristol-silicon/.github/main/assets/social-briss-docs.svg" alt="BriSS chip docs" width="100%"></p>

# BriSS chip docs

> 🌐 **Easier to read as a website:** [bristol-silicon.github.io/briss-docs](https://bristol-silicon.github.io/briss-docs/)

Everything about the **Bristol Silicon Society** chip in one place: a RISC-V (TinyQV) games chip with peripherals built by six teams, taped out on the Tiny Tapeout GF180 shuttle (TTGF27a, April 2027).

## New here? Read these in order

1. [start-here.md](start-here.md): what we're building and how it fits together
2. [setup.md](setup.md): get the tools working for your team's repo (skip this until group work starts; the coin counter has its own setup)
3. [how-peripherals-work.md](how-peripherals-work.md): registers, addresses and the bus, in plain English
4. [example-spec.md](example-spec.md): the coin counter's spec, a small worked example
5. [your-first-peripheral.md](your-first-peripheral.md): **build the coin counter yourself** (2–3 hours)
6. [example-walkthrough.md](example-walkthrough.md): a bigger peripheral, line by line
7. [writing-your-spec.md](writing-your-spec.md): how to write your team's SPEC.md
8. [example-spec-timer.md](example-spec-timer.md): a bigger finished spec (the Timer)
9. [git-guide.md](git-guide.md): Git in 10 minutes
10. [your-first-pr.md](your-first-pr.md): send your work in as a pull request
11. [coding-guide.md](coding-guide.md): rules for writing Verilog
12. [review-checklist.md](review-checklist.md): reviewing someone's pull request

## Reference

| Read this | When |
|---|---|
| [teams.md](teams.md) | Which team owns which repo |
| [system-spec.md](system-spec.md) | What the whole chip does: pins, clock, slots, size budgets |
| [glossary.md](glossary.md) | Every term in one place |
| [decision-log.md](decision-log.md) | Big decisions and why we made them |

## Timeline

| When | Milestone |
|---|---|
| Nov 2026 | Teams formed; first team social (30 Nov) |
| Dec 2026 | Tasks and spec questions released over Christmas |
| Fri 29 Jan 2027 | **Spec freeze**: register tables locked (changes need a `spec-change` issue) |
| Fri 12 Feb 2027 | v0.1 stubs of every peripheral pass T1 |
| Fri 5 Mar 2027 | v0.2: first real behaviour; first full-chip FPGA build |
| Fri 26 Mar 2027 | **Design freeze**: v1.0 of everything, under size budget |
| April 2027 | Integration, FPGA testing and tape-out on TTGF27a (exact deadline to be confirmed by Tiny Tapeout) |
