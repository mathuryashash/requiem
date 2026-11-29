# Track 1 run (29 Nov 2026)

The buy_button experiment ("Green buy button", experiment 6) after the demo reset, with 400 new shoppers from
`python loadgen/run.py convert --shoppers 400 --prefix t1_`. The script decides who buys (green 45%, grey 20%,
seeded), so the lift is script-made.

- `loadgen_20261129T113109Z_t1.json`: what the load generator sent (207 green, 193 grey; 99 and 50 purchases).
- `results_20261129T1132Z_buy_button.json`: Flagsmith's own results and exposures responses.
- `flagsmith_*.png`: the same results in the self-hosted Flagsmith UI (lift +84.6%, 95% interval +33% to +136%,
  chance to be best > 99%, SRM p-value 0.48).
