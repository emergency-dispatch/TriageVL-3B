# TriageVL-3B

Labels, splits and predictions for the paper
"TriageVL-3B: Distilling Vision-Language Models into a 3B Severity
Triage Aid for Emergency Dispatch" (TAIMMA 2027).

Images are not redistributed. Fire images: Home-fire (CC BY-NC 4.0),
Fire-VN; accident images: Zihan (Roboflow, CC BY 4.0) and web sources.
Environment: see requirements.txt.

## Contents

| Path | Rows | Content |
|---|---|---|
| `data/splits.csv` | 25,821 | `file_name`, `source` (fire / accident / road), `split` (train / val / test), `family_id` of the near-duplicate group. Road images are training only and have no family id. |
| `data/references.csv` | 25,821 | `file_name`, `split`, `class7` (F-L1 … A-L3, None), `traffic_jam`, `teacher_model` that produced the label before manual verification. |
| `predictions/*_test.jsonl` | 2,611 each | VLM outputs on the test split: `pred_class7`, `pred_traffic_jam`, `pred_tags`, `pred_rationale`, `raw_response`. |
| `predictions/*_test.csv` | 2,611 each | CNN outputs with class probabilities. |
| `predictions/triagevl3b_laptop384_300.csv` | 300 | Laptop RTX 3050 Ti run at 384 px, with the 512 px prediction on the same images. |
| `predictions/token_probabilities/` | 2,611 each | Seven-class probabilities from teacher forcing for the student and the three ablations. |
| `relabel/annotators_300.csv` | 300 | Blind relabelling by annotators A and B (`in_test_split` marks the 274 images in the final test split). |
| `relabel/rationale_faithfulness_100.csv` | 100 | Per-image judgements of rationale and tag faithfulness and of level support. |

Prediction files map to the paper as follows.

| File | Paper |
|---|---|
| `triagevl3b_test.jsonl` | TriageVL-3B, Tables 2–3 |
| `triagevl3b_deployed_prompt_test.jsonl`, `triagevl3b_deployed_no_translation_test.jsonl` | Deployed service prompt with and without the translation request, Sect. 3.5 |
| `qwen25vl3b_zeroshot_test.jsonl`, `qwen25vl7b_zeroshot_test.jsonl`, `qwen3vl32b_zeroshot_test.jsonl` | Zero-shot VLMs with the short instruction |
| `qwen3vl32b_rubric_test.jsonl`, `qwen3vl8b_rubric_test.jsonl` | Zero-shot VLMs given the rubric |
| `resnet50_test.csv`, `efficientnet_b0_test.csv`, `yolo11n_cls_test.csv` | Supervised CNNs |
| `token_probabilities/` | Tables 4–5 (student) and Table 6 (ablations) |

`pred_class7` is `invalid` when the output could not be parsed or broke the
constraint between type and level; such outputs count as errors.

## Reproducing the headline numbers

Seven-class accuracy is the share of test images whose `pred_class7` equals the
`class7` of `data/references.csv`; for example `triagevl3b_test.jsonl` gives 76.3%
and `qwen3vl32b_rubric_test.jsonl` 78.7%.
