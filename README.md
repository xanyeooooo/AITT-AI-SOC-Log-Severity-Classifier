# AITT — AI-Powered SOC Log Severity Classifier

Assignment for AI Tools & Techniques for Cybersecurity, Diploma in Cybersecurity & Digital Forensics, Ngee Ann Polytechnic. The brief required a classifier that assigns raw, unparsed security log text to one of four severity levels (Critical, High, Medium, Low), targeting 85% accuracy and a 30-second processing window. The implementation renders structured UNSW-NB15 flow records as synthetic log lines, degrades them to imitate messy SOC output, and classifies the text with TF-IDF features and logistic regression. It reached 82% accuracy and 0.78 recall on Critical alerts, missing the accuracy target and exceeding the recall target.

## Contents

| File | Description |
| --- | --- |
| `AITT-Report.docx` | Full assignment report |
| `AITT_Assignment_Dataset.zip` | Single file, `AITT_Assignment_Dataset.csv`: the UNSW-NB15 training split as distributed (175,341 flow records, 45 columns), used as the structured input to log construction |

## Approach

Each flow record is reduced to the fields that carry operational meaning, then written into a fixed text template (`raw_log_clean`) so the model reads vocabulary rather than column positions. Fields retained:

- Connection context: `proto`, `service`, `state`.
- Traffic volume: `spkts`, `dpkts`, `sbytes`, `dbytes`.
- Timing and behaviour: `dur`, `rate`, `sinpkt`, `dinpkt`, `sjit`, `djit`, `sttl`, `dttl`, `sload`, `dload`.
- A subset of the `ct_*` connection counters, kept short enough to remain readable.

The template output is then perturbed to simulate inconsistent log handling: random removal of segments, reordering of segments, removal of delimiters and irregular spacing. The perturbed string (`raw_log`) becomes the only model input, and the dataset is cut down to two columns, `raw_log` and `priority`.

Vectorisation uses TF-IDF over unigrams and bigrams, with `min_df=5` to drop rare tokens and `max_features=50,000` to bound the feature space. The classifier is logistic regression with `class_weight="balanced"`, chosen for training speed, interpretability and reasonable behaviour on short text. Evaluation covers accuracy, per-class precision, recall and F1, and a confusion matrix, since aggregate accuracy hides minority-class failure under this class imbalance.

## Severity mapping

| Attack category | Priority |
| --- | --- |
| Normal, Generic, Fuzzers | Low |
| Reconnaissance, Analysis | Medium |
| Exploits, Backdoor, Shellcode | High |
| DoS, Worms | Critical |

The mapping produces 114,184 Low (65.1%), 36,272 High (20.7%), 12,491 Medium (7.1%) and 12,394 Critical (7.1%) records, an intentionally imbalanced distribution that mirrors the rarity of severe alerts.

## Results

| Metric | Result | Target |
| --- | --- | --- |
| Accuracy | 82% | 85% |
| Weighted F1 | 83% | — |
| Critical recall | 0.78 | 0.75 |
| Critical precision | 0.33 | — |
| Low recall | 0.94 | — |

Recall for High and Medium is not reported separately. The model is risk-averse rather than balanced: because the balanced class weights and the overlapping text features leave many High and Medium records looking Critical, it predicts Critical whenever evidence is ambiguous. That lifts Critical recall above target but drives Critical precision to 0.33, so roughly two in three Critical predictions are false escalations, while Low, the majority class, is recovered at 0.94.

## Limitations

- Severity is derived from attack category through a fixed lookup, not from an independent severity judgement; the four levels are a labelling heuristic, and the model learns that heuristic rather than risk.
- False escalation is the dominant error mode. A precision of 0.33 on Critical moves triage work from Low to Critical rather than removing it, which is the opposite of the alert-fatigue reduction the brief set out to demonstrate.
- The log text is generated from structured fields, so it carries the same information as the tabular record. Robustness to real vendor log formats, which contain fields the dataset does not have, is untested.
- Only the UNSW-NB15 training split is used; the accompanying testing split is never evaluated, so 82% is a single estimate without a held-out check or cross-validation.
- The 30-second requirement is treated as a design constraint. The report asserts it is met but records no end-to-end timing.

## Key takeaways

- Structured flow data can be rewritten as text and still classified at 82%, which means a text model can consume log sources that were never parsed into fields.
- Class weighting shifted the error rather than reducing it: Critical recall rose to 0.78, but precision fell to 0.33.
- Aggregate accuracy is misleading here. With 65% of records in Low, recall of 0.94 on that class alone carries most of the headline figure.
- Perturbing the format (segment loss, reordering, lost delimiters) removed the need for a parser, but it also means the model keys on field vocabulary, not on log grammar.
- The 3-point shortfall against the accuracy target sits at the High/Medium boundary, where the two classes share most of their vocabulary.

## Notes

- Academic exercise carried out in an isolated environment against a public dataset (UNSW-NB15); no production systems were involved.
- The UNSW-NB15 training split is redistributed in the archive for reproducibility. It remains the work of its original authors (Moustafa and Slay, UNSW Canberra).
- The engineered two-column file (`raw_log`, `priority`) is not included; it is regenerated from the supplied CSV by the construction step.
- The report's data section states the training subset holds 82,332 records, but its own priority counts and the supplied CSV both total 175,341; 175,341 is used throughout this README.
