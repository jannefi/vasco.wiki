# Introduction

WCSFIX audit (smoke, N=60k detections / 83 tiles): Comparing historical pre‑WCSfix sex_*_xmatch_cdss_within5arcsec.csv (≤5″) vs WCS‑fixed (RA_corr/Dec_corr) TAP crossmatch at ≤5″ shows **extreme disagreement**. 

For Gaia: old hit=5.55% vs new hit=76.12%, with 70.99% of detections being new-only (old missed). For PS1: old hit=4.84% vs new hit=94.43%, with 89.59% new-only. Old hits are largely a subset of new (Gaia 92.4% retained; PS1 100% retained). 

Conclusion: legacy per‑tile within5″ artifacts are not valid for counterpart gating once WCS‑fix is introduced; downstream analyzers relying on these will be discarded/rewritten to use WCS‑fixed coordinates end-to-end.

## What WCSFIX means
The current "wcsfix" is a Gaia-tied polynomial correction of catalog RA/Dec or a sky→sky warping calibrated by Gaia. Current reference implementation: fit_plate_solution.py script. Note that when the use of this method will be expanded, this script will likely retire as is, but the design will be re-used.

FITS files returned by STScI provide a WCS close enough to compute sky coords for SExtractor, but we need an astrometric calibration step for  reliable cross-matching against other catalogs. This document contains test results and conclusions of this calibration method. 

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

# False-match tests 19-Feb-2026

I measured across the same 60K row dataset:

- Outer annulus matches (4–5″): 634
- Observed matches within 1″: 88,572
- Observed matches within 5″: 111,820

Using the standard “random matches ∝ area” assumption, we get:

Estimated false matches within 1″: 70.4 → false fraction ≈ 0.0795%
Estimated false matches within 5″: 1761.1 → false fraction ≈ 1.575%

Meaning:
At 1″, the implied chance‑coincidence contamination is tiny (~0.08% of matches). That’s essentially clean for gating purposes.
Even at 5″, the contamination estimate is only ~1.6% of matches, which is still quite modest given how dramatic the match-rate increase is in the WCSFIX audits.

## Conclusions

The canonical/WCS-fixed match explosion is not random. Random matches simply can’t explain order-of-magnitude increases when the estimated chance rates are ~0.06% (1″) to ~1.2% (5″). 

* 1″ gating is extremely “pure” (false-match ~6×10⁻⁴ of matches)
* 5″ gating is still reasonably safe from a false-match perspective (≈1.2% of matches), but it may be wider than necessary once coordinates are canonical

and because
* false‑match fraction at 2″ ≈ 0.21% (tight annulus 4.5–5.0″) and ≈ 0.27% (annulus 4–5″)
* ~94.7% of the ≤5″ matches retained at 2″ (and ~98.2% at 3″)

...we will be using 2-3" going forward (at least for updated Gaia/PS1 aka I_355_gaiadr3/ps1_dr2 with canonical coordinates). 2" is a good candidate, but using 3" is less risky in certain sky areas. 