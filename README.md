# Predicting Yield Strength of High-Entropy Alloys

Can physics-based composition descriptors predict the yield strength of
multi-principal element alloys, which descriptors matter most, and does the
model generalize to alloy systems it has never seen?

## Dataset
160 alloys (155 after averaging duplicates) with 14 composition descriptors and
measured yield strength, from Zenodo: https://zenodo.org/records/7675806

Original data sources:
- O.N. Senkov et al., J. Mater. Res. 33(19) (2018) 3092–3128.
- J.-P. Couzinié et al., Data in Brief 21 (2018) 1622–1641.
- S. Gorsse et al., Data in Brief 21 (2018) 2664–2678.

## Results
Coming soon.

## How to run
    python -m venv .venv
    pip install -r requirements.txt
Then open yield_strength.ipynb and Run All.