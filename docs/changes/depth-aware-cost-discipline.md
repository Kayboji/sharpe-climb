# Depth-aware cost discipline: trade less, trust the reference more, penalise thin pools

One change, constant-level only, built on head `aafda5b4c6c7b2895965ceee9ff869ad481bce4e`.
The head already earns most of its Sharpe from slow drift/reversion opinions; what it still
leaks is trading cost and exposure to pools whose depth has thinned (where the modelled
price impact of the reference trade is largest). This change leans the whole stack the
same way — fewer, more deliberate trades, and a stronger variance penalty where depth is
below its norm:

- `strategy/risk.js`: `SYM_DEPTH_BETA` 2.5 → 6. In both stress covariances a symbol whose
  pool depth sits below its norm gets its variance scaled up much more strongly, so the
  optimisers size down exactly where impact costs bite.
- `strategy/execution.js`: `BAND` 1.4 → 3 (wider no-trade band around the held book,
  in units of the leg's cost) and `JS_MULT` 1.35 → 1 (JITOSOL/SOL no longer carry an
  extra variance multiplier in the execution repricing; the pair hedge already prices
  their shared shocks).
- `strategy/challenger.js`: `CM_BASE` 0.08 → 0.16 with `CM_ADAP` 0.15 → 0: the
  challenger QP prices turnover at a flat, higher rate instead of a shadow-PnL-adaptive
  one, so it only trades where expected drift clearly pays the cost.
- `strategy/index.js`: `ANCHOR_W` 0.35 → 0.5 and `OUTER_HEAD_W` 0.3 → 0.5: the blended
  reference book leans more on the anchor sleeve and on the baseline head book against
  the challenger.
- `strategy/joint-book.js`: `REFERENCE` 55 → 80: the final joint book stays closer to
  the reference book's implied returns.
- `strategy/drift.js`: `SP_TILT` 1.2 → 2: a stronger JITOSOL–SOL spread-reversion tilt
  in the drift sleeve (the spread is one of the generator's learnable patterns).
- `strategy/drift-phases.js`: `NO_DRIFT` 0.25 → 0.1: the phase posterior puts less
  prior weight on paths having no drift at all.

No new code paths, no I/O, no randomness: the strategy stays deterministic and causal,
answers on the same contract, and turnover falls slightly.

Public-sample backtest (`tools/backtest.mjs`, 32 paths, in-sample): candidate Sharpe
7.16 vs head 6.70, Δ̂ +0.455 (SE 0.126, margin 0.335, ρ 0.991), Δ̂ at 2× costs +0.467,
turnover 0.98× the head's, mean gross 0.558, invested 99.4%, peek ic_hour 0.010,
deterministic. Both 16-path halves are positive (+0.39 / +0.54), and the same change
on price-mirrored copies of the samples gives Δ̂ +0.44. The desk's check runs on 256
fresh paths from the hidden prior, so these numbers are indicative only.
