# Introduction

WCSFIX audit (smoke, N=60k detections / 83 tiles): Comparing historical pre‑WCSfix sex_*_xmatch_cdss_within5arcsec.csv (≤5″) vs WCS‑fixed (RA_corr/Dec_corr) TAP crossmatch at ≤5″ shows **extreme disagreement**. 

For Gaia: old hit=5.55% vs new hit=76.12%, with 70.99% of detections being new-only (old missed). For PS1: old hit=4.84% vs new hit=94.43%, with 89.59% new-only. Old hits are largely a subset of new (Gaia 92.4% retained; PS1 100% retained). 

Conclusion: legacy per‑tile within5″ artifacts are not valid for counterpart gating once WCS‑fix is introduced; downstream analyzers relying on these will be discarded/rewritten to use WCS‑fixed coordinates end-to-end.

# Dataset / scope of the audit

Smoke audit population: 60,000 detections spanning 83 tiles (3 chunks). 

Old reference: historical per‑tile sex_gaia_xmatch_cdss_within5arcsec.csv and sex_ps1_xmatch_cdss_within5arcsec.csv (pre‑WCSfix). 

New reference: WCS‑fixed crossmatch at ≤5″ using canonical WCS‑fixed coordinates (RA_corr/Dec_corr carried forward).

GAIA (≤5″ old) vs GAIA (≤5″ new), N=60,000

Both old & new: 3,077 (5.13%)
Old-only: 253 (0.42%)
New-only: 42,592 (70.99%)
Neither: 14,078 (23.46%)

## Implications:

Old Gaia matches are mostly contained within the new set: 92.4% of old hits reproduce under WCS‑fixed gating (3,077/3,330).
But old gating misses the overwhelming majority of what becomes matchable: 70.99% are new-only.
New Gaia hit-rate at 5″ is 76.12% (45,669/60,000) vs old 5.55% (3,330/60,000), i.e. ~13.7× higher on the same rows.

**PS1 (≤5″ old) vs PS1 (≤5″ new), N=60,000**

Both old & new: 2,905 (4.84%)
Old-only: 0 (0.00%)
New-only: 53,754 (89.59%)
Neither: 3,341 (5.57%)

## Implications:

PS1 old hits are fully contained in new: 100% of old hits reproduce under WCS‑fixed gating.

Old gating misses almost everything: **89.59% are new-only**.

New PS1 hit-rate at 5″ is 94.43% (56,659/60,000) vs old 4.84%, i.e. ~19.5× higher on the same rows.

# Summary
The historical within‑5″ per‑tile crossmatch artifacts are not valid for counterpart gating once WCS‑fixed astrometry is adopted; using canonical WCS‑fixed coordinates yields order‑of‑magnitude higher match rates even at the same 5″ radius