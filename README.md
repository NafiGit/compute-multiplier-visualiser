# Compute Multiplier Visualiser

A single-file demo showing how compute multipliers compound. It is one `index.html` with inline CSS and JavaScript, with no dependencies or external assets.

**All numbers are demo data and illustrative arithmetic.** They do not describe any real training run, model, chip or lab.

## Concept

A compute multiplier is an algorithmic improvement that lets you train a model to the same capability with fewer chips. A medium one might halve the chips needed, and three halving multipliers together divide compute by eight.

Source of the concept: Anthropic, https://www.anthropic.com/news/expanding-safeguards-ai-research

## Run

From this directory:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.

## Controls

| Slider | Range | Default |
| --- | --- | --- |
| Baseline chips needed (demo number) | 100 to 100,000 | 8,000 |
| Number of multipliers found | 0 to 6 | 3 |
| Strength of each multiplier (compute saved) | 0% to 90% | 50% |

## Arithmetic

With baseline `B`, `n` multipliers and strength `s` (as a fraction):

- chips after = `B * (1 - s)^n`
- compute divisor = `B / chips after`
- percent saved = `(1 - chips after / B) * 100`

With the demo defaults: 8,000 chips, three 50% multipliers, gives 1,000 chips, an 8x divisor and 87.5% saved.

The model is deliberately simple: every multiplier has the same strength and they are assumed to be fully independent. Fractional chips are shown as is, rounded for display.

## Screenshots

![Compute multiplier visualiser at default settings: 8,000 demo chips, three 50 percent multipliers, 1,000 chips after, 8x divisor. Demo data only.](screenshots/default.png)

Default settings. Demo data only.

![Compute multiplier visualiser with six multipliers: 125 demo chips after, 64x divisor, 98.44 percent saved. Demo data only.](screenshots/six-multipliers.png)

Six multipliers. Demo data only.
