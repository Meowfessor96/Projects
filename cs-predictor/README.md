# Professional CS:GO predictor (MR15)

A historical CS:GO map and tournament predictor built in a single Jupyter notebook, [`test.ipynb`](test.ipynb). It uses professional match results and round equipment data from the [CS:GO professional matches archive](https://www.kaggle.com/datasets/mateusdmachado/csgo-professional-matches).

The notebook models the historical MR15 format, not the current CS2 ruleset. Teams switch sides after 15 rounds; a map is won at 16 rounds or continues into MR3 overtime after 15–15.

## What it does

- Loads a continuous two-year window ending on the last day with round-by-round equipment coverage. Qualifiers and smaller events are included when their records pass validation; there is no top-12 team cutoff.
- Checks that map results and equipment records agree, excluding forfeits, unfinished results, conflicting duplicates and unusable round records. Actual final winners are retained for overtime maps.
- Builds rolling team strength from Elo and historical rankings, using information available before each day.
- Fits monthly round models using earlier data, a 90-day decay half-life and up to one year of history. Team-specific Markov chains model transitions between four equipment tiers, with pooled estimates for sparse data and reduced weight for substantially changed lineups.
- Uses dynamic programming to estimate map win probabilities from the score, sides and equipment states. A strength-only model provides a comparison to the team Markov model.
- Evaluates pre-map and live predictions chronologically, including checkpoints before rounds 6, 11, 16, 21 and 26. It also compares models using paired Brier-score differences, with resampling by series.
- Replays seven historical playoff brackets from the semifinal stage and simulates the full IEM Beijing 2019 event, from group matches through the final. Each uses 10,000 simulated draws per model.

## Requirements and setup

- Python with Jupyter, NumPy, pandas, Matplotlib and a **CUDA-enabled PyTorch** installation.
- An NVIDIA GPU and a working CUDA-enabled Python kernel. The notebook raises an error if CUDA is unavailable; there is no CPU fallback.
- Internet access for the first download, unless the verified archive is already available locally.

Install the Python packages in your notebook environment, choosing a PyTorch build compatible with your GPU and CUDA setup. See the [PyTorch installation instructions](https://pytorch.org/get-started/locally/) for the appropriate command.

Open `test.ipynb`, select the CUDA-enabled kernel, and run the cells in order. The first run downloads the Kaggle archive if needed and checks its SHA-256 hash against the snapshot expected by the notebook. The notebook looks for `kaggle_csgo_professional.zip` in the current directory first, then in `C:\workspace\csgo_predictor_data`. It writes the download and generated CSVs under that Windows cache directory. Change `CACHE_DIR` in the first code cell if that path does not suit your system. The notebook also contains a machine-specific pandas fallback path; install pandas in your selected environment rather than relying on it.

To run the full Beijing event simulation, first run the preceding cells, then run the final cell under **Run the entire tournament — IEM Beijing 2019**. Its tables appear in the notebook.

## Outputs

The notebook displays evaluation tables, charts and tournament forecasts. It also writes these files to `CACHE_DIR/outputs`:

| File | Contents |
| --- | --- |
| `archive_events.csv` | Events represented in the archive |
| `premap_predictions.csv` | Held-out pre-map predictions |
| `live_predictions.csv` | Held-out live checkpoint predictions |
| `team_markov_transitions.csv` | Team equipment transition probabilities and weighted support |
| `tournament_backtest.csv` | Playoff champion forecasts and scores |
| `tournament_paths.csv` | Simulated playoff finalist and champion probabilities |

## Data and limitations

The saved notebook run covers **2 March 2018 to 1 March 2020**, with a held-out period starting on 1 September 2019. It reports 24,433 outcome maps and 23,295 maps with validated equipment data. Results may change if the code or verified archive snapshot changes; consult the notebook output for the current run.

Equipment values are observed buy tiers, not player bank balances. The archive only records equipment through round 30, so overtime uses a pooled side/strength profile instead of observed overtime equipment. Tournament simulations approximate vetoes with uniformly sampled map orders and average over starting sides; they are historical backtests, not live forecasts. The seven playoff events were selected because their series and formats could be reconciled with public records.
