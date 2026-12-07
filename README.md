# When to Ask and When to Refer: code for a fairness-aware Q-learning agent for depression screening

Code and result files for the manuscript "When to Ask and When to Refer: Fairness-Aware Reinforcement Learning for Depression Screening" (Tim Nusantara, Doctoral Program in Information Systems, Universitas Komputer Indonesia). The manuscript is being prepared for Jurnal Sinkron. Link to the published paper: [to be added after publication].

Archived release (v1.1.0): [https://doi.org/10.5281/zenodo.24928770](https://doi.org/10.5281/zenodo.24928770). Previous releases: v1.0.2 [https://doi.org/10.5281/zenodo.24834156](https://doi.org/10.5281/zenodo.24834156), v1.0.1 [https://doi.org/10.5281/zenodo.24536284](https://doi.org/10.5281/zenodo.24536284), and v1.0.0 [https://doi.org/10.5281/zenodo.24500109](https://doi.org/10.5281/zenodo.24500109). All versions: [https://doi.org/10.5281/zenodo.24500108](https://doi.org/10.5281/zenodo.24500108).

## What changed in v1.1.0

The main design is now the full reinforcement learning agent of notebook v6. The earlier design (v4.2) used a calibrated multinomial logistic regression to guess the severity band and let the agent choose actions on top of that guess. In v6 the logistic regression is removed: the agent sees only the number of extra items asked and the raw score of the answers seen so far, and it learns from rewards when to stop, which severity band to state, when to ask, and when to refer. The v4.2 notebooks are kept unchanged, and v4.2 is re-run inside the v6 notebook as a comparison.

## What this repository does

A short depression questionnaire saves time but misses some respondents who would score as severe on the full form. This code simulates a screening service in which a tabular Q-learning agent chooses, one step at a time, among seven actions:

| Action | Meaning |
|---|---|
| STOP with a band (5 actions) | End screening and state one severity band: normal, mild, moderate, severe, or extremely severe. |
| ASK | Request one more item from the hidden items (at most three, in the fixed order 16, 24, 5). |
| REFER | Send the respondent to a counselor, whose capacity is limited. |

The agent starts from the seven depression items of the 21-item Depression Anxiety Stress Scales (DASS-21). Hidden items come from the 42-item version (DASS-42). The state is the pair (number of extra items asked, raw score seen so far), 106 states in total. The reference label is the severity band computed from 14 DASS-42 depression items; only the simulator uses it, to compute rewards. Policies are trained with eight referral prices (lambda from 0.6 to 1.5), and one is selected on validation data under two rules fixed in advance: the counselor reviews at most 10% of respondents, and the age gap in missed severe cases stays within one percentage point. Evaluation uses five-fold cross-validation (test fold f, validation fold f + 1, training on the other three), so every respondent is tested exactly once.

## Repository layout

```
notebooks/   Colab notebooks (see below)
data/        empty; the raw data are NOT redistributed (see Data)
results/     result files written by the notebooks
requirements.txt
CITATION.cff
.zenodo.json
LICENSE
```

| Notebook | Purpose |
|---|---|
| `UjiCoba_v6_RLPenuh_Agen3Aksi_TimNusantara.ipynb` | Main notebook (v6, full RL, no logistic regression): data cleaning, five folds, environment with 106 states and seven actions, Q-learning, dynamic programming check, comparison policies, re-run of v4.2 on the same folds, five-fold cross-validation, the seed 42 split of v4.2, the final policy exported as `kebijakan_v6.json`, seed stability, 100-pass sensitivity, and figures. Stored with the outputs of its Colab CPU run of 6 December 2026. |
| `UjiCoba_v4.2_Agen3Aksi_TimNusantara.ipynb` | Earlier design (v4.2): prediction models for 7 to 10 items with a three-action agent on their output. Runs the single split with seed 42. |
| `Audit_v4.2_TimNusantara.ipynb` | Earlier design (v4.2): seven random splits, fairness and sensitivity checks; writes `cek_tambahan_v42.json`. |
| `Audit_v4.2_GPU_T4_pembanding.ipynb` | Comparison only, not a reference. The v4.2 audit code executed on the Colab GPU T4 runtime on 25 November 2026, kept to document runtime sensitivity. Do not use its numbers for reporting, and do not rerun it. |

## Data

The data are the open DASS responses of the Open-Source Psychometrics Project: https://openpsychometrics.org/_rawdata/ (file `DASS_data_21.02.19.zip`). The notebooks download this file themselves. The source page states no license, citation, or redistribution terms, so the file is not copied into this repository; please cite the source when reusing the data.

Cleaning (Step 0 of the v6 notebook): 39,775 raw rows are reduced to 34,583 after the validity check on fictitious words and to 28,474 after the age check (18 to 100 years); no exact duplicate rows remain.

The data are international, voluntary, online respondents and not Indonesian students. The agent is a simulation study of a decision method, not a validated clinical tool.

## How to run

Google Colab is the reference platform, because the reported numbers come from Colab runs.

1. Open a notebook from the `notebooks` folder in Google Colab.
2. Choose Runtime, Change runtime type, CPU, then Run all. Use the CPU runtime; other machines can give slightly different numbers for the v4.2 comparison (see Numerical sensitivity).
3. The v6 notebook takes about 4 to 6 minutes on the Colab CPU runtime; its five-fold cross-validation took 204 seconds in the stored run. Set `JALANKAN_PEMBANDING_V42 = False` in Step 1 to skip the v4.2 re-run.

Results are written to the folder named in the first cell of each notebook.

For a local run, create an environment with Python 3.13 and install the pinned packages:

```
python -m venv .venv
pip install -r requirements.txt
```

## Expected output (v6 notebook, Colab CPU run)

Pooled over the five test folds (28,474 respondents, 13,470 severe or extremely severe by reference):

| Policy | Referred | Extra items per respondent | Missed severe cases | False alarms |
|---|---|---|---|---|
| Full RL agent (v6) | 9.33% | 0.41 | 55 (0.41%; 95% CI 0.31 to 0.53) | 2.49% |
| Referral without asking (P5), same number of referrals | 9.33% | 0.00 | 125 (0.93%) | 2.79% |
| Ask everyone three items, then P5, same number of referrals | 9.33% | 3.00 | 44 (0.33%) | 2.18% |
| v4.2 logistic regression + RL, own lambda | 7.22% | 0.39 | 94 (0.70%) | 2.81% |
| Dynamic programming, own lambda | 9.11% | 0.25 | 79 (0.59%) | 2.36% |

Selected lambda per fold: 1.25, 1.10, 1.10, 1.25, 1.10. The age gap in missed severe cases was 0.50 percentage points. At comparable referral rates the v6 trade-off curve lies below that of v4.2 (for example 0.57% against 0.72% missed at about 8.2% to 8.5% referral). On the seed 42 split of v4.2, v6 (lambda 1.50) referred 416 and missed 10, whereas v4.2 (lambda 0.90) referred 480 and missed 7. The final policy, retrained on all respondents with lambda 1.10, is exported as `kebijakan_v6.json`; on its own training data it refers 9.3% and misses 45 (not a test result).

## Numerical sensitivity

The v6 agent uses no logistic regression, and its results were identical between the Colab CPU runtime and another x86_64 machine. The v4.2 comparison is sensitive to the machine and library versions: with identical package versions, the number of counselor reviews for seed 42 was 480 on the Colab CPU runtime and 477 on the Colab GPU T4 runtime and on another x86_64 machine, because floating-point behavior of the underlying linear algebra libraries can change a few borderline decisions. The GPU T4 comparison of the v4.2 audit (`notebooks/Audit_v4.2_GPU_T4_pembanding.ipynb`) is kept for that reason.

Package versions in the stored v6 Colab CPU run: Python 3.13.18, numpy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1.

## Limitations

1. The reference label is a score band from 14 DASS-42 items, not a clinical diagnosis, and it shares items with the answers the agent can see.
2. The counselor is assumed to be always right in the simulation.
3. All data come from one open archive of voluntary online respondents; no external validation was done.
4. The state (extra items, raw score) discards the answer pattern, so it is only approximately Markov, and dynamic programming is a comparison under a Markov assumption rather than an absolute upper bound.
5. The referral limit is applied on validation data, so referrals on test data can exceed it slightly (10.4% in one fold).

## Ringkasan dalam bahasa Indonesia

Repositori ini memuat kode untuk naskah tentang agen Q-learning pada skrining depresi dengan data terbuka DASS. Notebook utama sekarang v6: agen RL penuh tanpa regresi logistik, dengan tujuh aksi (berhenti sambil menetapkan salah satu dari lima tingkat keparahan, tanya satu pernyataan tambahan, atau alihkan ke konselor) dan 106 keadaan, dievaluasi dengan validasi silang lima lipatan. Notebook v4.2 tetap disimpan sebagai rancangan sebelumnya dan dijalankan ulang di dalam v6 sebagai pembanding. Data mentah tidak disertakan dan diunduh langsung dari Open-Source Psychometrics Project. Colab dengan runtime CPU adalah platform acuan.

## How to cite

Please cite the archived release through the DOI above, and the manuscript once published. See `CITATION.cff`.

## License

Code is released under the MIT License (see `LICENSE`). The DASS data belong to the Open-Source Psychometrics Project and are not covered by this license.
