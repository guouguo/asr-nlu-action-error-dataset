# Action-Level Error Propagation in an On-Device ASR-NLU System

This repository accompanies the manuscript **Action-Level Error Propagation and Decision Redundancy in an On-Device ASR-NLU System for In-Vehicle Voice Control** by Shaosong Guo and Xin Ma.

## Release contents

| Material | Files |
| --- | --- |
| Audio603, 603 test utterances from eight speakers | [WAV files](data/audio/audio603/), [reference transcripts and intents](data/splits/audio603.csv), [deployed outputs](evaluation/audio603_results.csv), and [comparison predictions](evaluation/audio603_predictions.csv) |
| Validation160, 160 validation utterances from two speakers | [WAV files](data/audio/validation160/), [reference transcripts and intents](data/splits/validation160.csv), and [cross-platform consistency summary](deployment/validation160_consistency_summary.json) |
| Text1351, 1,351 within-ontology text items | [Inputs and reference intents](data/labels/text1351.csv) and [BERT, Rule, and agreement predictions](evaluation/text1351_predictions.csv) |
| Stress500, 500 template-generated stress items | [Inputs, reference intents, and generation fields](data/labels/stress500.csv) and [frozen predictions](evaluation/stress500_results.csv) |
| Stress-R, 270 character-perturbation control items | [Original and edited text, reference intents, edit records, two annotator labels, and saved predictions](data/labels/stress_r_inventory.csv). The set contains 51 edited items and 219 unchanged items. |
| Normalization rules and coverage | [Frozen configuration](config/normalization_text_only_v1_rules.json) and [per-rule statistics](config/rule_level_statistics.csv) |
| RK3588S full-chain replay | [Consistency and runtime summary](deployment/formal603_replay_summary.json) |

The frozen `explicit_command` configuration uses 112 object rules and 27 action rules. The nine `strict_reject_aliases` entries apply to the separate strict policy. The [release manifest](RELEASE_MANIFEST.csv) gives file-level SHA-256 checksums and record counts where applicable.

## Recomputing action-level counts

The Audio603 predictions include gold intent and transcript, ASR text, normalized text, Rule output, Raw and Normalized BERT top-1, logit margin, maximum softmax probability, confidence-rejection outputs, and deployed final output. To derive the Raw Rule–BERT output, keep the Rule label when its actionable prediction matches Raw BERT and use `REJECT` otherwise.

| Audio603 configuration | FA | FR | WA |
| --- | ---: | ---: | ---: |
| Raw BERT | 1 | 9 | 27 |
| Normalized BERT | 1 | 5 | 7 |
| Margin Reject (4.0) | 0 | 12 | 3 |
| MSP Reject (0.9848441481590271) | 0 | 15 | 1 |
| Raw Rule–BERT | 0 | 42 | 0 |
| Rule-only | 0 | 18 | 0 |
| Deployed Rule–BERT | 0 | 18 | 0 |

For Audio603, FA is an actionable prediction among 138 `REJECT` examples. FR is `REJECT` on an actionable example. WA is a wrong actionable prediction on an actionable example. The latter two counts use 465 actionable examples as their rate denominator. On Text1351, BERT has 14 FA, 0 FR, and 0 WA. Rule-only and Rule–BERT each have 0 FA, 63 FR, and 0 WA.

## Data access and checkpoint provenance

See the [data statement](DATA_STATEMENT.md) for availability and consent. BERT training and validation text, training and inference source code, and the fine-tuned BERT weights are retained by the research group as part of an ongoing project. The public artifacts support metric recomputation from saved inputs and outputs. Running the full pipeline requires the implementation and model assets separately.

The ASR system uses the Mandarin WeNet U2++ Conformer model pretrained on WenetSpeech, from the `wenetspeech_u2pp_conformer_libtorch.tar.gz` runtime package in the [official WeNet model list](https://github.com/wenet-e2e/wenet/blob/main/docs/pretrained_models.md). The deployed Encoder, CTC, and Decoder ONNX components were derived from the frozen `final.zip` (SHA-256 `e082a7ff71fbe858f34c1bcd1bfee635c4ac14d9fa21730321beed3b3e1c6b98`).

The NLU classifier was fine-tuned from `bert-base-chinese` with AdamW, batch size 16, three epochs, and seed 42. The checkpoint with the highest Macro-F1 on the 749-utterance text validation split was retained. The `model.safetensors` SHA-256 is `815f0dcba000959e34343370cfcf325d11bea5782549dc6d4a2ba7d595ccd66a`. The corresponding `config.json` SHA-256 is `30d1bac77b931a39888f4015794d4d0f8f5442ec3d7a9dc1fe2820a10b02cae2`.

## Replay flag and scope

`UNRESOLVED_EXECUTION_COUNTER_PROVENANCE` concerns the historical offline evaluation execution count. One historical counter is recorded as `0` and the other as `null`. The subsequent full-chain replay has its own sample-level record of 603 completed samples, zero sample reruns, and 603/603 exact matches at each of the five recorded stages. This replay characterizes deployment and runtime on Audio603.

Validation160 supports validation, threshold selection and runtime checks. Text1351 is within-ontology and may contain related template families across splits. Stress500 is a template-generated stress test. Standalone sample-level flags for the 47/14/18 error-propagation partition are outside this release.

## License

The released materials are licensed under [CC BY-NC 4.0](LICENSE).
