# Team submission — CardioVUS Challenge

Team name: REPLACE_ME  
Student 1: REPLACE_ME  
Student 2: REPLACE_ME

## Setup

Document the commands to create a clean, pinned Python environment here.

## Train

Document the command that trains your final model from `data/train.csv` and `data/validation.csv`, saving a model artifact.

## Predict

Implement and verify this interface:

```bash
python predict.py --input <variants.csv> --model <model.joblib> --output <predictions.csv>
```

The output is a CSV with the header `variant_id,score`. Exactly one finite score per input ID.

## Hyperparameter search

Document the command, objective, seed, parameter search space and budget. Save every trial in `hpo/trials.csv`.

## Reproduction and limitations

Explain how the evaluation is replicated with no network/API keys. State model limitations.
