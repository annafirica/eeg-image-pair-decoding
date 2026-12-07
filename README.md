# When do single images become separable in human EEG?

Time-resolved pairwise decoding of EEG responses to 2,016 image pairs in 10 subjects (THINGS-EEG2),
benchmarked against a same-image noise baseline.

Group project for NSC 4V90.001 Neural Data Science (Prof. Lakshminarasimhan), UT Dallas, Spring 2026.

![Decoding time course, all subjects](figures/fig1_decoding_time_course_all_subjects.png)

## Questions

1. Can a classifier tell apart the EEG responses to two different images?
2. How long after image onset is that separability highest?
3. Which image pairs are most and least separable, and does that follow semantic category?

## Results

**1. Yes, in every subject.** At peak latency, decoding of different-image pairs sits far above the
same-image control in all 10 subjects. The control stays at chance (AUC 0.500 ± 0.004 at peak), and so
does decoding before image onset (0.497 ± 0.003).

**2. Separability peaks at 110–120 ms.** The peak is at 110 ms in 7 subjects (1–6, 8) and 120 ms in
3 (7, 9, 10). Peak AUC ranges from 0.759 to 0.879. In subject 1, decoding is above chance from 60 ms
through the end of the window at 190 ms (one-sample t-test per bin, Bonferroni α = 0.05/30).

![Test vs. control at peak](figures/fig3_test_vs_control_at_peak.png)

**3. The least separable pairs tend to share a category.** I took each subject's 50 highest- and 50
lowest-AUC pairs at peak and kept pairs that appeared in at least two subjects' lists.

| | Pairs | Share at least one category |
| --- | --- | --- |
| All sampled pairs (chance) | 2,016 | 13.5% |
| High-AUC pairs | 105 | 5.7% |
| Low-AUC pairs | 105 | 31.4% |
| Low-AUC pairs, agreed by ≥ 3 subjects | 32 | 43.8% |

The most separable pairs share a category less often than chance, and the least separable pairs more
than twice as often. Images from the same category produce more similar EEG patterns at peak latency,
so they are harder to tell apart. This analysis is exploratory: the category labels were applied after the AUCs were computed.

![AUC matrix sorted by category](figures/fig4_auc_matrix_by_category.png)

Peak timing is consistent across people, but peak strength is not. Subjects differ in peak AUC
(one-way ANOVA, F = 260.6), and 42 of 45 subject pairs differ under a 3,000-iteration bootstrap.

## Method

- **Data:** THINGS-EEG2 test set (Gifford et al., 2022), as distributed for the course: 10 subjects,
  200 images, 80 repetitions each, 17 posterior channels, 10 ms bins from −100 to 390 ms. Images were
  shown for 100 ms with a 100 ms blank, so the next image appears at 200 ms. I trimmed to −100–190 ms
  so the next image can't leak into the analysis.
- **Pairs:** 64 of the 200 images, chosen at random (seed 42), giving 2,016 unique pairs.
- **Classifier:** logistic regression (liblinear, C = 1.0) at each of the 30 time bins, 160 trials ×
  17 channels per pair, 3-fold stratified CV, scored by ROC AUC.
- **Noise baseline:** for each of the 64 images, its 80 repetitions are split into two random halves
  and decoded against each other, 10 times. There is nothing real to separate, so this measures what
  the classifier finds in noise alone.
- **Statistics:** Welch's t-test (different pairs vs. controls at each subject's peak); per-bin
  one-sample t-tests with Bonferroni correction; one-way ANOVA and pairwise bootstrap CIs across
  subjects.

## Limitations

- Only 64 of the 200 images were sampled, so results may not hold for every pair.
- The 2,016 pairs reuse the same 64 images, so they are not independent. The per-subject t-tests
  (t = 61.8–101.6) overstate precision. The stronger evidence is that the effect holds in all 10
  subjects separately.
- 17 posterior channels allow no source localization.
- 3-fold CV and 10 split-half repetitions were used to keep the run time manageable.
- The category analysis is post hoc.

## Running it

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab eeg_image_decoding.ipynb
```

The decoding results for all subjects are in `results/` (AUCs only, no EEG), so the notebook reproduces
every figure and test without the raw data. To redo the decoding itself (a few hours), put the
subject arrays (`sub-01.npy` … `sub-10.npy`) in `data/` and set `RUN_DECODING = True`. The raw-data
figure also needs `data/sub-01.npy`.

```
eeg_image_decoding.ipynb   full analysis
data/                      200_images_27_categories.csv (raw EEG arrays go here, not committed)
results/                   sub-XX_different_aucs.npy (2,016 × 30), sub-XX_same_aucs.npy (64 × 30)
figures/                   README figures
```

## Team

- **Anna Firica:** most of the code
- **Ren Szabo:** part of the code

## References

- Gifford, A. T., Dwivedi, K., Roig, G., & Cichy, R. M. (2022). A large and rich EEG dataset for
  modeling human visual object recognition. *NeuroImage, 264*, 119754.
  [doi:10.1016/j.neuroimage.2022.119754](https://doi.org/10.1016/j.neuroimage.2022.119754)
- Cauchoix, M., Barragan-Jason, G., Serre, T., & Barbeau, E. J. (2014). The neural dynamics of face
  detection in the wild revealed by MVPA. *Journal of Neuroscience, 34*(3), 846–854.
  [doi:10.1523/jneurosci.3030-13.2014](https://doi.org/10.1523/jneurosci.3030-13.2014)
