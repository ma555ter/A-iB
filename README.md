[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25090965.svg)](https://doi.org/10.5281/zenodo.25090965)

# A-iB — Non-Binary Disjunction-Cancellation Operator (`!i`)

**Level:** L5 (Unified Synthesis & Non-Binary Logic)  
**Related Cores:** [Goryunov-Hawking-Universe](https://github.com) (`10.5281/zenodo.24691419`) · [Information](https://github.com) (`10.5281/zenodo.25023913`)

## Overview
**A-iB** formalizes the non-binary operator **`A !i B`** (*Staccato `!¡` Legato*), which resolves forced binary disjunction (`0` vs `1`) into a third structural state (`!i`, Fano parity `0x16`) closed under Carlström's total wheel algebra (`Ω = 0/0`, `0x80`).

## Quick Verification
```bash
python3 src/a_ib_operator.py
```

## Repository Contents
- `SPECIFICATION.md` — Formal domain $\mathcal{W} = \{0, 1, !i, \Omega\}$, truth table, and algebraic identities
- `src/a_ib_operator.py` — Executable truth-table evaluator and axiom checker
- `tests/test_a_ib.py` — Automated test suite (GitHub Actions CI)
