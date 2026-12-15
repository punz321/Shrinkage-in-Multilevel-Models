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

## References

The three-model comparison, the choice of what drives shrinkage, and the data-removal idea follow these sources. All code in this repository is our own.

* Clark, M. (2019). *Shrinkage in Mixed Effects Models*. https://m-clark.github.io/posts/2019-05-14-shrinkage-in-mixed-models/
* Mahr, T. J. *Plotting partial pooling in mixed-effects models*. https://www.tjmahr.com/plotting-partial-pooling-in-mixed-effects-models/
* Vasishth, S. et al. *Linear Mixed Models in Linguistics and Psychology: A Comprehensive Introduction*, section "Shrinkage in linear mixed models". https://vasishth.github.io/Freq_CogSci/shrinkage-in-linear-mixed-models.html

## Data and software

* Data: the `Exam` dataset from the R package `mlmRev`.
* Models: `lme4` (Bates, Mächler, Bolker & Walker, 2015, *Journal of Statistical Software*, 67(1)).
