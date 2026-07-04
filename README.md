# WC Truth — Teams-Outcomes Critique (Layer 3)

Independent Layer-3 critique of the Teams-Outcomes experiment path (Flywheel node `f3550a0b`).

**Central claim:** WC title-path knockout matches that reached penalties averaged 1.77 goals vs 2.75 in decided matches (gap -0.98; n=153 1982–2022).

**Critique finding:** All headline numbers reproduce exactly. However, **94% of the -0.98 goal gap is structural**, not tactical: 0-0 AET games (34% of shootouts) are definitionally in the shootout bucket and cannot appear in the decided-match bucket. Removing those 12 games collapses the gap from -0.98 to -0.06 goals.

The genuinely surprising claim is: **83% of WC penalty shootouts since 1982 resolved from a 0-0 or 1-1 draw.**

## Reproduce

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
# export KAGGLE_API_TOKEN=...
python3 scripts/critique_analysis.py
```

Outputs `artifacts/critique_assessment.json` and `artifacts/hero_critique_structural.{png,svg}`.

## Verdict

**AMBER-GREEN** — numbers correct, effect is real, but the framing needs refinement to acknowledge the structural mechanism. Conditionally promotable after reframing.
