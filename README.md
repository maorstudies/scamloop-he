# ScamLoop-HE 🛡️
**Attacker-defender training for robust Hebrew SMS phishing (smishing) detection**

HIT · Large Language Models and Applications

Team: Maor Sabatani, Opal Asraf

**Status (midterm, week 9):** real Hebrew test set N=121 · native synthetic Hebrew beats translated English (Macro-F1 0.91 vs 0.37) · attacker–defender loop pilot done.

## Project Motivation
Israeli phones receive a steady stream of Hebrew scam SMS messages (delayed packages, tax debts, fake banks and government services). We found no public labeled Hebrew smishing dataset (searched Hugging Face, Kaggle, arXiv and Hebrew NLP resource lists, Nov 2026); existing multilingual spam sets are machine-translated and skip Hebrew. Scammers also keep rewording to evade filters.

## Problem Statement
- **Input:** a Hebrew SMS message
- **Output:** scam / legitimate (main) + scam type: bank, delivery, government, toll, loan, investment, prize, other (secondary)
- **Research question:** Does iterative adversarial training on synthetic Hebrew SMS data improve smishing detection on independently collected real Hebrew messages, compared with native-Hebrew training alone and a translated-English baseline?
- **Secondary question:** Does it also catch a scam type held out from training?

## Related Work
| Work | What they did | Gap |
|---|---|---|
| [Scam Shield](https://arxiv.org/abs/2511.01746) (Chang et al., 2025) | LLM rewrites scams to look legit; one fine-tuning pass (English) | No iterative retraining |
| [Adversarial Robustness in Smishing Detection](https://arxiv.org/abs/2608.12889) (2026) | Evasive SMS made with Gemini to attack classifiers (English, Swahili) | Retraining left as future work |
| [COVA](https://arxiv.org/abs/2604.11752) (2026) | Attacker and victim LLM agents generate scam dialogues (English) | No detector in the loop |
| [SMS Spam Multilingual Collection](https://huggingface.co/datasets/dbarbedillo/SMS_Spam_Multilingual_Collection_Dataset) | Spam SMS machine-translated to 21 languages | No Hebrew |

## Visual Abstract
See the midterm slides in `slides/`.

## Datasets Used or Collected
| Dataset | N | Scam / Legit | Use |
|---|---|---|---|
| Real Hebrew SMS (team & family phones + public reports, PII removed) | 121 | 71 / 50 | Test only - never used for training or tuning |
| Native synthetic Hebrew v2 (gpt-4o-mini, 16 generic scenarios × 10) | 160 | 80 / 80 | Cond. 2 training (136 / 24) |
| Translated English (UCI SMS Spam → opus-mt-en-he) | 200 | 100 / 100 | Cond. 1 baseline (170 / 30) |

- Labeling: binary label + 8 types. Independent double labeling on 52 messages: Cohen's κ = 0.85 (label), 0.88 (type).
- Leakage check: max char-n-gram similarity between synthetic v2 and the test set = 0.29.
- Known issue: 82/160 synthetic messages contain placeholders (example.com, 123456) - fixed in v3.
- Next: real test set to 150 (+29 legitimate); synthetic v3 to 2,000 messages.

## Data Augmentation and Generation Methods
1. Attributed generation: label and attributes are sampled first (scam type × impersonated entity × urgency × evasion tactic × style), then an LLM writes the message
2. Attacker-defender loop: each round the attacker rewrites 200 caught scams; a message evades if the defender labels it legitimate; the defender retrains on evading messages plus a replay buffer of earlier rounds
3. Quality control: LLM judge for realism + hand-checked sample for realism and label correctness; MD5 deduplication

## Experimental Design
Same defender (DictaBERT) and same real test set in all conditions:
1. Translated English (baseline)
2. Native Hebrew synthetic only
3. Native + static attacker data (generated in advance)
4. Native + attacker loop (ours)

Conditions 3 and 4 receive the same amount of attacker data, so the only difference is adaptive feedback.

**Leakage control:** synthetic data built from generic scenarios (no test-set brands or domains); near-duplicates removed; the real test set is never used for training or model selection.

## Input/Output Examples
| SMS (real, from test set) | True | P(scam) |
|---|---|---|
| שלום אדוני. קיימת פעילות חשודה בחשבונך. היכנס עכשיו כדי לאשר את חשבונך bit.ly/2nErX6A | scam | 0.90 |
| פרסומת ממועדון יותר: 8 ימים 8 מבצעים בריקושט... did.li/Q5hTY להסרה השב הסר | legit | 0.08 |

## Models and Pipelines Used
- Defender: DictaBERT (`dicta-il/dictabert`); SetFit only if time allows
- Baselines: majority class; TF-IDF + logistic regression; DictaBERT trained on translated English data
- Translation: Helsinki-NLP/opus-mt-en-he
- Attacker: gpt-4o-mini via OpenRouter (open local LLM as an option)
- Judge: LLM-as-a-judge from a different model family

## Training Process and Parameters
- AdamW, lr 2e-5, 4 epochs, batch 16, max_length 128, seed 42, 85/15 stratified split
- Loop pilot: 50 attacks × 2 rounds, judge + MD5 dedup audit, evaded scams + 1:1 legit replay
- Next: full loop with a held-out adversarial set, URL normalization and a matched static baseline
- API key is read from Colab Secrets, never stored in notebooks

## Metrics
- Precision / Recall / F1 and Macro-F1 on the real test set (main) and on a held-out scam type (secondary)
- Evasion rate: % of the 200 new attacker scams per round labeled legitimate (loop stops below 5% or after 5 rounds)
- Realism: LLM judge and human sample; Cohen's kappa for judge-human agreement
- SHAP for error analysis

## Results
Real Hebrew test set, N=121:

| Model | Accuracy | Precision (scam) | Recall (scam) | Macro-F1 |
|---|---|---|---|---|
| Majority (always scam) | 0.587 | 0.587 | 1.000 | 0.370 |
| DictaBERT - translated (Cond. 1) | 0.587 | 0.587 | 1.000 | 0.370 |
| TF-IDF + LR - synthetic v2 | 0.777 | 0.940 | 0.662 | 0.777 |
| **DictaBERT - native synthetic (Cond. 2)** | **0.909** | **0.941** | **0.901** | **0.907** |

Error analysis (11 errors): real-brand financial/official notices flagged as scam (4 FP), promo-like scams without urgency (4 FN), short generic scams near the threshold (3 FN).

Loop pilot: evasion 19.15% (9/47) → 2.00% (1/50). Limitation: all attacks used `.test` links and evasion was not measured on a held-out set; addressed in the full loop.

Single seed; confidence intervals and 3 seeds planned for N=150.

## Repository Structure
- slides/ - presentations (PPT + PDF)
- code/ - Python files and notebooks
- data/ - generated and collected data (JSON / CSV)
- results/ - experiment results
- visuals/ - figures and visual abstract

## Team Members
- Maor Sabatani
- Opal Asraf
