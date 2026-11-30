# Gene Finding with Hidden Markov Models

This project predicts whether each DNA base belongs to an **exon (`E`)**, **intron (`I`)**, or **intergenic region (`G`)**. It compares a first-order Hidden Markov Model (HMM) baseline with higher-order, codon-aware, splice-boundary, and explicit-duration models.

## Main notebook

Open and run [`UE24CS352A_Gene_Finding_HMM_Final.ipynb`](UE24CS352A_Gene_Finding_HMM_Final.ipynb) from top to bottom. It contains the data checks, exploratory analysis, model implementations, held-out evaluation, visualizations, and test prediction pipeline.

## Dataset

Place these files in the same directory as the notebook:

- `train_sequences.txt` — one DNA sequence per line, using `A`, `C`, `G`, and `T`.
- `train_labels.txt` — one matching label sequence per line, using `E`, `I`, and `G`.
- Optional: `test_sequences.txt` — one unlabeled DNA sequence per line for final predictions.

Each sequence line must align with the label line at the same position, and both lines must have equal length. The notebook includes checks for record counts and sequence/label lengths.

## Running the notebook

Use Python 3 with Jupyter Notebook or JupyterLab. The notebook uses NumPy, pandas, Matplotlib, Seaborn, and scikit-learn. Numba is used to accelerate HSMM decoding when available.

1. Open the notebook from the project directory so its relative data paths resolve.
2. Run all cells in order.
3. Review the held-out comparison and figures in the notebook.
4. To generate predictions, put `test_sequences.txt` beside the notebook and run the final cell. Predictions are written to `test_predictions.txt`, one predicted label sequence per line.

The notebook uses a fixed seed (`42`) to split the 1,000 labeled sequences into 800 training and 200 held-out evaluation records. If the optional test file is absent, the prediction function is defined but no output file is created.

## Models compared

| Model | Main idea |
|---|---|
| Baseline 3-state HMM | Learns initial, transition, and single-base emission probabilities with Laplace smoothing; predicts with Viterbi decoding. |
| Second- and third-order context HMMs | Use longer hidden-state histories and emissions based on overlapping three-base DNA contexts. |
| Splice-site sub-state HMM | Splits the three labels into 13 boundary/body substates, then maps predictions back to `E`, `I`, and `G`. |
| Codon-phase HMM | Splits exons into `E0`, `E1`, and `E2` phases, with codon-position-dependent emissions. |
| Nucleotide HSMM | Learns explicit segment-duration distributions with single-base emissions. |
| Codon HSMM | Adds codon emissions for exon segments and restricts exon durations to multiples of three. |
| GeneStructureHSMM | Adds states that track gene/exon position; evaluated with Viterbi and posterior decoding. |

## Held-out results

The primary metric is base-level **Exon F1**. Results below are from the notebook's 200-record held-out split, not from a separate hidden challenge test set.

| Model | Accuracy | Exon precision | Exon recall | Exon F1 |
|---|---:|---:|---:|---:|
| Baseline 3-state HMM | 0.6934 | 0.7688 | 0.6914 | 0.7281 |
| Second-order context HMM | 0.8144 | 0.8474 | 0.8367 | 0.8420 |
| Third-order context HMM | 0.8142 | 0.8473 | 0.8364 | 0.8418 |
| Splice-site sub-state HMM | 0.6950 | 0.7736 | 0.6948 | 0.7321 |
| Codon-phase HMM | 0.7649 | 0.8308 | 0.7575 | 0.7925 |
| Nucleotide HSMM | 0.8307 | 0.8664 | 0.8413 | 0.8536 |
| Codon HSMM | 0.8483 | 0.8685 | 0.8635 | 0.8660 |
| GeneStructureHSMM (Viterbi) | 0.8555 | 0.8736 | 0.8687 | 0.8712 |
| GeneStructureHSMM (posterior) | **0.8815** | **0.8837** | **0.9015** | **0.8925** |

The GeneStructureHSMM with posterior decoding is the top model by held-out base-level exon F1 in this run. This is a model-selection result on one split; it is not a hidden-test score.

## Notes and assumptions

- The data analysis found that all 6,016 labeled exon segments in this dataset have lengths divisible by three. The codon HSMM uses this dataset-specific pattern; real exon lengths need not each be divisible by three because reading frame can continue across introns.
- The splice-boundary substates are assigned from label positions and neighboring segments. The implementation does not verify that the DNA bases at those positions are canonical motifs such as `GT` or `AG`.
- Posterior decoding chooses the most probable coarse label at each base after aggregating state probabilities. These per-position choices need not equal the single most probable complete path returned by Viterbi.
- The reported exact-boundary exon F1 is a separate, much stricter metric than the base-level exon F1 used as the main target.
- The final prediction model is fit on all 1,000 labeled sequences after held-out evaluation. Evaluate it on a separate labeled test set before treating its performance as independently verified.

## Outputs

The notebook saves figures under `figs/` and, when `test_sequences.txt` is present, writes predicted labels to `test_predictions.txt`.
