# IMDb Sentiment Analysis — Final Project Report

## Objective
Implement and compare a custom LSTM, pretrained AWD-LSTM using the ULMFiT workflow, and pretrained BERT for binary IMDb sentiment classification.

## Dataset and protocol
- Dataset: IMDb movie reviews; train=21250, validation=3750, test=25000.
- Labels: 0 = negative, 1 = positive.
- Validation data was split from training data using stratification and a fixed seed.
- The official test split was held out for final evaluation.

## Measured test results
| Model | Accuracy | Precision | Recall | F1 | Best epoch | Training minutes |
|---|---:|---:|---:|---:|---:|---:|
| Custom LSTM | 0.8044 | 0.8297 | 0.7661 | 0.7966 | 6.0 | 1.84 |
| AWD-LSTM (ULMFiT) | 0.9290 | 0.9350 | 0.9222 | 0.9285 | 5.0 | 73.83 |
| BERT | 0.9215 | 0.9234 | 0.9193 | 0.9213 | 1.0 | 17.52 |

## Methodology
- Custom LSTM: training-only vocabulary, tokenization, truncation/padding, embedding layer, bidirectional LSTM and binary classification head.
- AWD-LSTM/ULMFiT: pretrained AWD-LSTM language model adapted to IMDb text, followed by supervised classifier fine-tuning.
- BERT: bert-base-uncased WordPiece tokenizer, [CLS]/[SEP] special tokens, attention masks and a two-class classification head.

## Interpretation
Use the measured scores and loss curves to determine which model performed best. Pretraining can improve representations and convergence, while BERT typically has higher computational and memory requirements. The measured result—not an assumed ranking—should support the conclusion.

## Limitations
- Fixed sequence lengths truncate long reviews.
- Results depend on runtime hardware, training duration, hyperparameters and library versions.
- A small hand-written robustness probe is qualitative only.
- Training-time comparisons are hardware- and implementation-dependent.

## Reproducibility
- Random seed: 42.
- Device: cuda.
- See run_configuration.json and saved history CSV files for experiment settings and learning curves.

## Conclusion
Complete this paragraph after reviewing your measured results: identify the best-performing model, compare its F1-score with the custom LSTM, discuss convergence and computational cost, and cite one or two error-analysis examples.