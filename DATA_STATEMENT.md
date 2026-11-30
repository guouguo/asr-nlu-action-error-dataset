# Data Release Statement

This repository provides 603 test and 160 validation WAV utterances, corresponding reference transcripts and intent labels, the Text1351 and Stress500 evaluation sets, the 270-sample Stress-R control set, saved per-sample predictions, the frozen normalization rules and coverage statistics, and deployment summaries.

Written participant authorization covers public release, sharing and download of the released Audio603 and Validation160 recordings. The released speaker IDs and filenames are pseudonymous. The research group retains consent forms, identity records, identity mappings and institutional correspondence.

The BERT training and validation text, implementation source code, and fine-tuned BERT checkpoint are retained by the research group as part of an ongoing project. Third-party runtime artifacts and weights are available from their respective providers subject to their terms; the [README](README.md#data-access-and-checkpoint-provenance) identifies the WeNet source package and the frozen artifacts used in the study. Metric recomputation from the public predictions is available for the configurations and datasets listed in the README.

The public [replay summary](deployment/formal603_replay_summary.json) separately reports the historical execution-counter documentation issue and the subsequent 603-sample replay results.

The released materials are distributed under the [Creative Commons Attribution-NonCommercial 4.0 International license](LICENSE).
