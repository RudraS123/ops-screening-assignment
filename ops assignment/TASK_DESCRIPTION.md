# OPS Screening Task

## Goal

Build a short Jupyter notebook that applies **TabPFN** to a mobility dataset and evaluates the model using a **time-aware split**.

This task is meant to assess:

- Python and notebook fluency
- ability to work with a new ML library
- awareness of temporal leakage
- basic model evaluation and interpretation
- ability to document decisions clearly

## Files included

- Dataset: `data/lee_screening_sample.csv.gz`
- Graduate extension dataset: `data/wildfire_grad_extension.csv`
- Starter notebook: `notebooks/assignment_starter.ipynb`
- Package list: `requirements.txt`

## Data size

- Main screening dataset: about `285 KB` compressed
- Graduate extension dataset: about `5 MB`


## Main task

Use `data/lee_screening_sample.csv.gz` to build a notebook that:

1. Loads the dataset and briefly inspects its structure.
2. Applies reasonable preprocessing for a temporal tabular model.
3. Creates a **time-based train/test split** using:
   - `EVENT_DATE = 2022-09-23 16:00:00`
4. Trains a `TabPFNRegressor` model.
5. Evaluates performance on the test set.
6. Summarizes your modeling decisions and limitations.

Treat this as a **regression** problem with:

- target column: `m_all_gps`

## Minimum requirements

Your notebook must include all of the following:

- A short explanation of the dataset and the prediction task
- A leakage-safe train/test split based on time
- At least one simple baseline for comparison
  - example: persistence using a lag, linear regression, or a tree baseline
- A `TabPFNRegressor` model
- At least two evaluation metrics
  - recommended: `MAE` and `R2`
- A short discussion section at the end

## Important constraints

- Use a **Jupyter notebook** for the submission.
- Do **not** use a random train/test split.
- Do **not** use future information in your features.
- If you add lag features, explain your logic clearly.
- If compute is limited, you may subsample training rows, but you must document it.

## Model access and environment note

`TabPFN` model weights are hosted on Hugging Face and the model page is gated:

- `TabPFN`: [https://huggingface.co/Prior-Labs/tabpfn_2_5](https://huggingface.co/Prior-Labs/tabpfn_2_5)

To use `TabPFN`, you should expect to:

- create or log into a Hugging Face account
- request or accept access on the model page
- generate a Hugging Face token if needed
- make sure your Python environment can authenticate when downloading the model

Please document the setup steps you used inside the notebook or in a short markdown cell.

For reference, `TabICL` is open-access and available here:

- `TabICL`: [https://huggingface.co/jingang/TabICL](https://huggingface.co/jingang/TabICL)

## Suggested workflow

1. Explore the columns and missing values.
2. Decide which columns should be excluded from the feature matrix.
3. Build a small number of simple temporal features if helpful.
4. Split train/test using `EVENT_DATE`.
5. Fit a simple baseline.
6. Fit `TabPFNRegressor`.
7. Compare results and discuss what you learned.

## Deliverables

Submit:

- one completed notebook
- any small helper file if you use one
- a short note on package installation or environment issues, if relevant

## Graduate extension

Graduate student applicants should also complete the following extension using `data/wildfire_grad_extension.csv`.

Minimum extension:

1. Use the first 99 columns as targets and the remaining columns as contextual features.
2. Convert the data into a long tract-time format.
3. Add at least one lag feature.
4. Run a rolling daily evaluation for the `0h` delay setting.
5. Train and evaluate either:
   - `TabPFNRegressor`, or
   - `TabPFNRegressor` plus `TabICLRegressor`
6. Report `MAE` and `RMSE`.

Nice-to-have extensions:

- evaluate all three delay settings: `0h`, `24h`, and `48h`
- compare `TabPFN` and `TabICL`
- discuss batching or memory constraints explicitly
- add a simple baseline for context
- explain why rolling evaluation is more appropriate than a random split
