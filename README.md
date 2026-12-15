# Shrinkage-in-Multilevel-Models

This project explores **shrinkage in multilevel models** by comparing three approaches: complete pooling, no pooling, and partial pooling.

Using school-level data, it examines how partial pooling combines group-level information with the overall population mean to produce more stable estimates, particularly for groups with smaller sample sizes.

The analysis covers:
- Fitting and comparing complete, no-pooling, and partial-pooling models.
- Understanding variance components and the Intraclass Correlation Coefficient (ICC).
- Visualising shrinkage in school-level estimates.
- Evaluating out-of-sample predictive performance using repeated train-test splits.
- Investigating estimate stability through repeated data-removal experiments across schools of different sample sizes.

The project demonstrates the trade-offs between pooling strategies, focusing on how partial pooling can improve estimate stability without necessarily producing large gains in predictive performance.
