# VASCO POSS‑I Replication — Technical Summary 

Status: Draft (2026‑02)

Pipeline version: Post‑1.6 with WCS corrections, morphology gates, full MNRAS 2022‑compatible filtering

Scope: Technical description of the workflow, filters, datasets, and preliminary findings

# 1. Overview
This Wiki documents an independent, open‑source re‑implementation of the image‑processing and catalog‑comparison workflow described in:
Solano, Villarroel & Rodrigo (2022), MNRAS 515, 1380–1391
“Discovering vanishing objects in POSS I red images using the Virtual Observatory”.
The goal is:

* to faithfully reproduce the published **intent**,
* to document all software and filtering stages openly,
* to enable reproducibility,
* to provide transparent stage‑wise counts, and
* to invite community review and independent verification.

This page is not an evaluation of any external work.
It simply reports what our pipeline does, what data it produces, and which aspects may require further investigation.

All code and configuration files are open source in the main repository.
The raw dataset (≈2 TB) cannot currently be published due to size, but the entire workflow is reproducible from public sources (DSS1‑red via STScI, Gaia/PS1 via CDS/VizieR, NEOWISE via IRSA TAP, etc.).

# 2. Methodology Summary

Our pipeline performs the same logical steps described in MNRAS 2022 §2–3, including:

## 2.1 Source extraction

Two‑pass SExtractor:

Pass 1: initial detection
PSFEx: build per-tile PSF
Pass 2: PSF‑aware detection


Thresholds identical to the paper:

FLAGS == 0
SNR_WIN > 30
morphology gates:

SPREAD_MODEL > -0.002
2 < FWHM_IMAGE < 7
ELONGATION < 1.3
symmetry and size constraints


## 2.2 Cross‑matching (CDS)

* Gaia EDR3 (I/350/gaiaedr3)
* Pan-STARRS DR2 (II/389/ps1_dr2)
* Match radius: ≤5 arcsec
* Proper-motion backpropagation (Gaia → POSS epoch) for high‑PM veto

Note! Check out this [document](Confusion%E2%80%90table-summary) as it may have implications in future versions

## 2.3 Spike / bright‑star removal

* USNO‑B‑based magnitude–distance rule reproduced as described
* Implemented as a post-detection filter
* Behaviour aligned with MNRAS §2(iv)

## 2.4 SCOS cross‑scan comparison

* DSS vs. SuperCOSMOS scan comparison
* Objects present in one scan but not the other are flagged as artefacts. 
* Follows MNRAS §3(iii) logic 

## 2.5 External catalog filters (“VOSA-like” sets)

We implemented the same catalog families listed in MNRAS:

* NEOWISE / CatWISE / unWISE - **note** no IR catalogs should be used 
* KiDS, SkyMapper (via VOSA)
* GALEX
* PTF (IRSA GATOR and TAP)
* VSX
* Astrographic Catalogue (when applicable)
* Skybot asteroid lookup
* etc.

Each detection carries a structured drop_reason[] ledger documenting all filters passed/failed.

## 2.6 Optional post‑processing stages

These go beyond the MNRAS paper but are explicitly marked:

* Tile‑level WCS correction using Gaia-tied plate models
* NEOWISE L1b Single Exposure (Post‑1.5) flag propagation **note** NEOWISE IR catalog should not be used in future
* Hybrid IR‑aware finalization (Post‑1.6)
* DuckDB‑based exporting and unioning
* Plate‑region enrichment and tile→plate mapping

These steps do not modify the upstream MNRAS‑compatible logic.

# 3. Dataset and Coverage - 15-Feb-2026

We processed:

* Tiles total: 8 144
* Tiles with final outputs: 8 102
* PASS2 detections: 12.54 million
* Coverage target (statistical): ~25% of POSS‑I northern sky (Dec ≥ −30°)
* All processing strictly POSSI‑E only

The code enforces:

* canonical plate ID via REGION
* FITS‑header sanity checks
* clean deduplication within tiles
* optional global deduplication using 0.5″ tolerance


# 4. Preliminary Results and related discussions

After applying all MNRAS‑compatible filters:

Golden survivors: 150 objects across ~8.1k tiles
[Dataset is available here](https://github.com/jannefi/vasco/blob/main/metadata/survivor_set_150_rows_1502-2026.csv)

About this dataset: survivor_set_150_rows_1502-2026.csv is a curated 150-row mini set intended for quick downstream checks and examples. Each row is keyed by row_id and includes tile_id, plate_id, date_obs_iso, and per-row sky coordinates (RA,Dec). As a sanity check, all rows fall within ±1.5° of their tile centers (tripwire check: 150 checked, 0 outliers).

These survivors represent objects:

* present on POSS‑I red DSS1 scans,
* passing all morphology gates,
* with no Gaia/PS1 match ≤5″,
* with no IR match in NEOWISE/CatWISE/unWISE,
* with no SCOS matches,
* not identified in PTF/VSX,
* not associated with known asteroids (Skybot strict+wide),
* present in both DSS and SCOS scans (unless missing SCOS coverage)

Their coordinates and tile metadata are published directly from the pipeline outputs.

We make no claims about their physical origin. These are simply the objects remaining after all filters.

## Information received and their possible consequences 

We have received information concerning the use of Infrared catalogues. IR catalogues were not used to perform dataset reductions in MNRAS 2022, or in later related papers by Villaroel et al. Therefore this project will no longer use any IR catalogue going forward. 

# 5. Comparison to MNRAS 2022 and future steps

Our stage‑wise numbers do not reproduce the MNRAS 2022 survivor counts (298 165 initial candidates → 5 399 survivors).

This divergence affects primarily the pre‑catalog filtering stages, not IR filters.

At this point:

The reason for the difference is not fully known.
Our pipeline implements the published MNRAS filtering logic.
However, the upstream dataset (their unpublished “A” set) is not defined in detail in the paper.
The MNRAS tessellation/scan pipeline may differ from our tile‑based approach in ways that meaningfully influence early-stage counts.

**Note on Watters et al. (2026 preprint)**
A 2026 preprint by Watters et al. analyzes the publicly available S (298 165) and R (5 399) datasets from MNRAS 2022.
The paper raises several methodological questions about spatial non‑uniformity, plate sampling, and dataset definitions.
Because this work is not peer‑reviewed, we reference it cautiously:

Some of the observations in Watters et al. (2026, preprint) appear consistent with the differences we see in early-stage counts, but formal conclusions cannot be drawn yet. The comments may be helpful context for future examinations.

We do not endorse or oppose the preprint’s conclusions; we simply note that the issues they raise (coverage gaps, RA/Dec striping, scan‑chain artefacts, missing southern plates, etc.) overlap with areas that could plausibly influence divergences between pipelines.
We welcome future community validation and expert review.

## Future steps 

Situation as of 17-Feb-2026.

After receiving more details from Dr. Villarroel, this project will no longer do comparisons of MNRAS within‑5 parity CSVs, any parity‑driven dashboards, figures or jobs. There are too many unknowns and Watters et al. pre-print claim confirmations, that it's not meaningful to compare  our work to MNRAS 2022 or later related publications. Our main goal must therefore change. We aim to reproduce the **intent** of MNRAS-2022. We will keep the main pipeline largely intact, but downstream analysis will be replanned, and if needed, re-implemented. We might change/add external optical catalogs and the sequence in which they are called. We also currently consider using WCS-fixed coordinates with all external catalog queries. 

# 6. Limitations and Open Questions

Per our Interpretation Policy:

* No optical transient claims can be made without microscopic examination of original POSS‑I negatives.
* No technosignature interpretations are appropriate for copy‑scan detections alone.
* Plate artefacts remain a possibility for any given detection.
* Our code may still contain errors, and we invite contributions and reviews.
* MNRAS upstream dataset definitions remain unclear, so differences cannot yet be fully resolved.

We emphasize that all results are preliminary and subject to change as the pipeline evolves or external catalogs update.

# 7. Reproducibility and How to Run the Pipeline

The entire workflow is open‑source:

* Two‑pass SExtractor/PSFEx configuration files
* All morphology filters
* All catalog‑matching scripts (CDS TAP, IRSA TAP, Skybot)
* All post‑processing (DuckDB, tile mergers)
* Extensive logging, drop‑reasons, and cross‑scan logic
* Full WCS correction scripts

Please see the repository README for:

* installation
* Docker image
* running SExtractor/PSFEx
* step‑wise execution (run-random.py)
* NEOWISE L1b fetchers (Post‑1.5) - retired from use
* tile‑to‑plate mapping scripts


# 8. Future Work

Planned improvements include:

* deeper comparison of survivor geometries
* re‑running with extended PSF models
* enhanced plate‑edge diagnostics
* community-invited code review from astronomers familiar with photographic surveys
* optional publication of a reduced dataset (positions + metadata)
* support for POSS‑I blue plates for cross‑band confirmation
* optional SCOS‑only fallback plate geometry analysis

We will continue to update this page as the project develops.

# 9. Contact and Contributions

Contributions are warmly welcome.

* bug reports
* reproducibility tests
* code improvements
* reviews by plate‑photography experts
* statistical robustness analyses
* suggestions for public dataset packaging

Feel free to open GitHub issues or submit PRs.
