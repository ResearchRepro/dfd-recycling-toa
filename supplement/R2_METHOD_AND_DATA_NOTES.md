# R2 method and data notes

The underlying Lens corpus contains 3,128 analytical patent families. The original final gate retained 347 families in 73 nonempty field-function intersections; 29 assignments used direct-parser evidence. The R2 comparison fixes the original function vocabulary and field labels to examine the assignment stage, with abstract-only and matched title-abstract inputs.

The stricter eligibility rule requires positive TV, TR and ROS, a substantive CPC field other than Y10, at least two supporting families, and exclusion of the expert-rejected field-function pair. None of the seven original candidates meets all requirements. Four distinct unverified combinations appear in different alternative settings; none recurs. TN was not recomputed in the stability analysis because it is not an eligibility gate.

The jurisdiction gate decomposition distinguishes unconditional field-gate and function-gate rates from the function-gate rate conditional on field passage. These rates describe the selected corpus; they do not establish a cause of CPC coverage differences or the accuracy of translations.

Provenance: R2 downstream and gate tables are the compact post-processing reconstruction of the earlier inspected R2_COMPACT_RESULTS ZIP, using verified printed aggregates. The original complete run output was not mounted when this addendum was assembled. The Kim comparison table is copied directly from R2_KIM_COMPARISON_COMPACT.zip. The notebook is the same benchmark code provided for the Colab run. It reports the fixed-seed assignment stage, not a full implementation of Kim et al. (2026). Original individual expert sheets were not recovered; no new paired classification accuracy was calculated. The original patent records and restricted annotations are not redistributed.

Numerical precision: displayed aggregate values may be rounded to the precision of the original run output; manuscript tables use stated rounding.
