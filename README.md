# IPXG

**IPXG: Impossible Paradox Geometry** — the cut locus invariant as the essence of impossibility.

An impossible figure is characterised by the holonomy pair

H(C_c) = (tau_{C_c}, epsilon_{C_c})

of the braided depth bundle over the camouflage segment: epsilon quantifies *how much* the depth assignment fails, tau records *how* it fails. The two are two projections of one discrete-connection holonomy, not independent data.

## Contents

| File | Description |
|---|---|
| `IPXG_v8_17_EN.tex` | English manuscript |
| `IPXG_v8_17.tex` | Chinese manuscript |
| `ipxg_engine.py` | geometry generation and invariant computation |
| `IPXG_v8_17_reproduction.py` | reproduces Table 1 (four-branch classification) |
| `selftest.py` | engine self-test (includes Example 4.4 check) |
| `table1_raw_pairs.csv` | raw data for Table 1 (213 entries) |
| `APPENDIX_REPRO.md` | reproduction steps and expected output |

## Main results

- **Strict refinement.** Over the forgetful fibre, the partition induced by iotapx is strictly finer than that induced by the four mainstream invariants (Penrose cohomology, Ghrist Z2, Ghrist torsor, Meschers harmonic form).
- **Multi-ring independence.** On a single ring tau degenerates and the refinement load is carried by c and Delta-theta; on the double-loop four-bar, the two components are non-conjugate (transposition vs 3-cycle), so tau acts independently.
- **Four-branch numerics.** 10 097 shared-face pairs: A 1155, B 8853, C 0, undetermined 89; true violations 0. Undetermined pairs are reported as the resolution limit of the criterion, not as non-conjugate.
- **Recognition as an upper bound.** The reconstruction proposition shrinks the breakpoint candidate set to a non-empty monotonically decreasing upper-bound set R — not a minimal set.

## Reproduce

    pip install numpy
    python selftest.py
    python IPXG_v8_17_reproduction.py

## Compile

    xelatex IPXG_v8_17_EN.tex    # English
    xelatex IPXG_v8_17.tex       # Chinese

## Known open items

- Partial sufficiency: the fibre-isomorphism reconstruction from (tau, epsilon, Delta-theta) is stated but not yet constructed.
- B(P_C) is still descriptive; a fully formal subquotient definition is pending.
- The English translation has not been compiled in this environment; compile locally before citing.

## Cite

    @article{IPXG2026,
      author = {Weiping},
      title  = {Impossible Paradox Geometry: The Cut Locus Invariant as the Essence of Impossibility},
      year   = {2026},
      note   = {GitHub repository weiping223/IPXG}
    }

## License

MIT. See `LICENSE`.
