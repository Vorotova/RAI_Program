# RAI_Program
Reliable estimation of patient outcomes in oncology

This repository contains a small research pipeline for reliable estimation of patient outcomes in oncology using causal inference on observational data. The core goal is to estimate treatment effects-primarily ATE (average treatment effect) and CATE/ITE (heterogeneous/individual effects)-rather than simple correlations, with standard preprocessing and diagnostics to make estimates more robust.
The workflow trains causal models (including tree/forest-based methods such as Causal Forest–style estimators) to capture non-linear heterogeneity, then outputs effect summaries and uncertainty-aware results (e.g., confidence intervals via resampling where applicable) for downstream analysis
