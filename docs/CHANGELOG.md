# Changelog

All notable changes to this project are documented in this file.

## v0.0.13 (2026-07-23)

### Fixed

- `input_resampled.mgz` was always curated as a `T1w` BIDS file, even when the
  gear's input was a `T2w`, `FLAIR`, or other modality scan. Output curation
  now detects the input's modality (from Flywheel classification metadata,
  falling back to the input filename) and labels `input_resampled` accordingly,
  defaulting to a generic `input` suffix if the modality can't be determined.
  See `utils/curate_supersynth_output.py` (`detect_input_modality`) and
  `utils/README_CURATION.md`.
