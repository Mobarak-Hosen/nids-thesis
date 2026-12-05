# NIDS Thesis

Starter scaffold for a network intrusion detection system (NIDS) thesis project. Add the source datasets, demo PCAPs, trained model artifacts, and report when they are available; placeholder files currently preserve the directory layout without inventing those assets.

## Project layout

```text
nids-thesis/
├── data/
│   ├── raw/                  # Original CSV datasets
│   ├── processed/            # clean.csv, train.csv, test.csv
│   └── pcap/                 # Demo PCAPs: benign, DoS, PortScan
├── models/                   # scaler, label encoder, trained models, selected features
├── src/                      # Preprocessing, training, evaluation, and replay pipeline
├── app/                      # Streamlit application
├── results/
│   ├── tables/
│   └── figures/
├── reports/
├── requirements.txt
└── README.md
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
python -m pip install -r requirements.txt
```

The scripts in `src/` and `app/` are starter modules and need implementation before use.
