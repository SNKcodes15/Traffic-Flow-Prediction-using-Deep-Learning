# Traffic Flow Prediction using Deep Learning

A reproducible project that implements a deep learning model (LSTM) to forecast traffic flow from historical sensor data.

## Features
- Data preprocessing pipeline (CSV -> normalized sequences)
- PyTorch LSTM forecasting model (seq2seq style)
- Training, validation, evaluation scripts
- Synthetic data generator for quick testing
- Jupyter notebook demo for EDA and training

## Requirements
See `requirements.txt`. Recommended: Python 3.9+, GPU optional.

## Quick start
1. Install requirements:
   ```bash
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
2. Put dataset CSV(s) in `data/raw/` (or use the synthetic generator).
3. Preprocess:
   ```bash
   python data/synthetic_generator.py --out data/raw/synthetic.csv
   python src/utils.py --preprocess --input data/raw/synthetic.csv --out data/processed/
   ```
4. Train:
   ```bash
   python src/train.py --data data/processed/train.npz --val data/processed/val.npz --epochs 50
   ```
5. Evaluate:
   ```bash
   python src/evaluate.py --model checkpoints/best.pt --data data/processed/test.npz
   ```

## Dataset suggestions
- METR-LA, PEMS-BAY: widely used traffic datasets. You can adapt preprocessing to those CSV formats.
- Or start with `data/synthetic_generator.py`.

## How to upload to GitHub
```bash
git init
git add .
git commit -m "Initial commit - traffic flow prediction project"
gh repo create traffic-flow-prediction --public --source=. --remote=origin
git push -u origin main
```

## License
MIT
