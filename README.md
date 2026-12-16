# Furstenberg-Sarkozy Square-Difference Exponent Lower Bound: C_4b >= 0.7580764655425

Standalone AST-zero-float exact-integer certificate establishing

  C_4b >= 303230586217 / 400000000000 = 0.7580764655425,

improving on [Chen2026] (37903823277/50000000000 = 0.75807646554) by +2.5e-12.

## Method

Tightens the 9-component exact rational budget allocation across the 6 Paley
prime chains (3, 7, 11, 31, 59, 103), the (5, 43) monotone endpoint retiming
(4,913 words, 6,031,254 directed edges), the (19, 23) doubled concavity chord
schedule (13,286,025 words), and the 317-leaf depth-23 binary first-return
dictionary (31,056 directed 2-adic constraints) of [Chen2026], achieving exact
budget surplus `sum(f_m) - alpha = 67/5000000000000 = +1.34e-11 > 0`.

## Verification

```bash
python3 -W error verify_c4b.py
```

- Pure Python stdlib (`int` + `Fraction`), 0 AST float violations, zero `math` import.
- Checks all 4 pinned input SHA-256s, all 6 Paley chains, all 6,031,254 (5,43)
  edges, all 13,286,025 (19,23) chord vertices, all 31,056 binary 2-adic
  constraints, all 9 exact 2^160 log/power inequalities, and rejects 6/6
  planted-error negative controls.
- Runtime: ~2.7s, peak RSS ~70.2 MB.
- `c4b_cert.json` SHA-256: `ebe34489bf831cbb5257ca1c0805dfcfc8cd71af701a7385a377effa9fc5d822`.
