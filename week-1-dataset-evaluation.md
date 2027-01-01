# Week 1 dataset evaluation

31 December 2026 · WeCare research prototype

## Shortlist and prediction task

Use the Nigerian Multi-Magnification Digital Colposcopy dataset as the primary candidate for a research baseline that predicts **normal versus abnormal clinician colposcopic impression** from a post-acetic-acid digital colposcopy image. Treat the reference label as a patient/examination-level impression. Evaluate at patient level and record how multiple images from one patient contribute to the result. The three candidates provide zero verified biopsy-linked patient labels for the Week 1 assessment, so a histopathology-defined CIN2+ endpoint requires a separate source. [Technical concept note](Technical_Concept_Note_Digital_Colposcopy.pdf) · [Nigerian data descriptor](https://doi.org/10.1016/j.dib.2026.112633)

| Candidate | Acquisition and verification | Fitness for WeCare |
| --- | --- | --- |
| Nigerian Multi-Magnification Digital Colposcopy v1 | Downloaded and checked against the repository SHA-256. All 3,356 images decoded. | **Primary candidate.** 332 patients with binary expert colposcopic impressions and patient IDs. Begin with post-acetic-acid views after confirming the stage and image-selection rules. [Mendeley Data](https://doi.org/10.17632/j5mhfhxrwj.1) |
| INTELKAMAT v2 | Downloaded all eight files and matched their published checksums. 933 of 934 original frames decoded successfully. | **Supplementary.** Suitable for view or quality pipeline checks and exploratory transformation-zone work on assessable views. Its labels cannot score the Nigerian abnormality endpoint. [Zenodo v2](https://doi.org/10.5281/zenodo.22768429) |
| Intel & MobileODT | Authenticated Kaggle access verified. The competition ZIP transfer is tracked under `data/raw/intel-mobileodt-kaggle/`. | **Fit for the competition’s anatomy task.** Type 1/2/3 are cervical anatomy labels. Use the Nigerian cohort for the abnormality baseline defined above. [Kaggle data](https://www.kaggle.com/competitions/intel-mobileodt-cervical-cancer-screening/data) · [Competition rules](https://www.kaggle.com/competitions/intel-mobileodt-cervical-cancer-screening/rules) |

## Nigerian Multi-Magnification Digital Colposcopy v1

The public file is `data/raw/nigeria-v1/colposcopy-data-in-brief.zip`. Its SHA-256 is `11ca3393318c5c80a27fa20f6530d0f5e4718d9112e38eeebf4254852b6e3759`. The dataset deposit lists CC BY 4.0. The repository landing page describes 345 people and three classes. The ZIP has the two-class hierarchy and exact image and patient counts reported by the paper. [Mendeley Data](https://doi.org/10.17632/j5mhfhxrwj.1) · [Data descriptor](https://doi.org/10.1016/j.dib.2026.112633)

| Label | Patient folders | Images | Post-acetic-acid filename candidates |
| --- | ---: | ---: | ---: |
| Normal | 210 | 2,134 | 1,081 |
| Abnormal | 122 | 1,222 | 610 |
| Total | 332 | 3,356 | 1,691 |

- **Reference standard.** The paper describes expert visual assessments reviewed by at least two gynecologists, with disagreement resolved by consensus. The abnormal label reflects visual findings such as acetowhitening, punctation, or mosaicism. Cytology was available for some of the source cohort and did not determine the labels. The release has no structured biopsy outcomes. [Data descriptor](https://doi.org/10.1016/j.dib.2026.112633)
- **Independent cases and duplicates.** All images map to a `buth_` patient folder, with 8–17 images per patient and a median of 10. Each patient belongs to one class. SHA-256 checks on JPEG bytes and decoded pixels found 34 duplicate groups with 35 redundant frames, all within the same patient. Near-duplicates were outside this check.
- **Acquisition metadata.** The release has 1,663 `p` and 1,691 `po` filename prefixes, with both prefixes represented for all 332 patients. Two files have ambiguous stage names. This count uses the paper’s `p` and `po` phase convention. Released files use names such as `po4b.jpg`, with numeric tokens mostly 1–4. The tokens need a verified mapping to actual magnification before they can be used as zoom labels. [Data descriptor](https://doi.org/10.1016/j.dib.2026.112633)
- **Image quality.** All 3,356 files decoded as 640 × 480 RGB JPEGs. The paper reports original 2048 × 1536 capture. No frame met the paper’s severe mean-brightness or low-contrast cutoffs using grayscale statistics on the released files. The archive lacks the paper’s `quality_flags.csv` and CVAT JSON, so the reported 82 sharpness flags could not be matched to files. An OCR spot check on 30 images detected date or time patterns, consistent with the paper’s examples. Check where overlays fall before choosing a crop or mask. A clinician still needs to review usable views and visibility of fine detail. [Data descriptor](https://doi.org/10.1016/j.dib.2026.112633)
- **Coverage.** The images come from one hospital in Nigeria using a controlled acquisition protocol. The release supports internal development and patient-grouped evaluation. Performance across sites, equipment, and patient populations needs independent data. [Data descriptor](https://doi.org/10.1016/j.dib.2026.112633)

## INTELKAMAT v2

All eight release files are in `data/raw/intelkamat-v2/`. Each file matches Zenodo’s published checksum. All 934 frame filenames match the image manifest. Pillow decoded 933 as 1280 × 960 RGB JPEGs, with no exact duplicates among the decoded images. The checksum-verified archive includes one truncated JPEG, `MUP_007_IMG_12.jpg`. It is outside the reference-view subset and should be excluded from image processing. All 24 annotated reference photos decoded and matched the reference map. [Zenodo v2](https://doi.org/10.5281/zenodo.22768429)

The verified patient and image tables join cleanly across 30 Bulgarian patients and 934 unique frames. Each patient contributes 6–69 frames, with a median of 26.5. The transformation-zone distribution is type 1 in 14 patients, type 2 in 7, and type 3 in 9. The metadata identifies 24 reference views spanning 22 patients. Only 23 frames across 21 patients are marked assessable for transformation-zone type, including two assessable type 2 patients. The other views inherit the patient label, and 910 lack an assessability judgment. The release gives no histopathology, cytology, or HPV results. Examination stage is recorded as unknown for all 934 frames. The single-centre cohort was selected for adequate imaging sequences, which limits its use for testing severely degraded inputs. The dataset is released under CC BY 4.0. [Zenodo v2](https://doi.org/10.5281/zenodo.22768429) · [Data descriptor](https://doi.org/10.3390/data11100263)

## Intel & MobileODT

The intended use for this download is the Kaggle competition. The authenticated API and the official ZIP index both listed 8,734 files. The ZIP is 46,062,526,784 bytes and contains the labeled training and additional sets, 512 stage 1 test images, the stage 2 test archive, and competition metadata. [Kaggle data](https://www.kaggle.com/competitions/intel-mobileodt-cervical-cancer-screening/data)

| Cervix type | Training JPEGs | Additional JPEGs |
| --- | ---: | ---: |
| Type 1 | 250 | 1,191 |
| Type 2 | 781 | 3,567 |
| Type 3 | 450 | 1,976 |
| Total | 1,481 | 6,734 |

These are file counts from the current release paths. Kaggle documents three training-label corrections. Its note lists image `80.jpg` under Type 1, while the current archive lists that image under Type 2. Reconcile the note with the current release before moving files or recalculating class counts. The competition describes Type 1/2/3 anatomy among cervices considered normal in its data. It flags repeated patients or same-session images and variable quality in its additional set. The file listing uses numeric image names and does not establish patient IDs sufficient for an independent patient-level split. The class labels fit the competition, with type 2 accounting for about 53% of training files. [Kaggle data](https://www.kaggle.com/competitions/intel-mobileodt-cervical-cancer-screening/data) · [Competition rules](https://www.kaggle.com/competitions/intel-mobileodt-cervical-cancer-screening/rules)

The checksum-checked audit sample is `data/raw/intel-mobileodt-kaggle/labeled-audit-sample.zip`. It contains a reproducible random sample of 24 training JPEGs and nine additional JPEGs, with all three cervix types represented in each set. All 33 decoded as RGB JPEGs with no exact byte duplicates in this sample. Image sizes were 2448 × 3264, 3096 × 4128, and 3120 × 4160. Three files carried EXIF orientation tags. The sample includes `fixed_labels_v2.csv` and `removed_files.csv`, with 1,821 and 197 data rows, respectively. The audit did not inspect test images or assign any new labels. The full archive transfer writes progress to `data/raw/intel-mobileodt-kaggle/download-progress.json` and verifies every ZIP entry before publishing the final archive filename.

## Week 2 handoff

1. Build the manifest keyed by patient and source file. Record label, image dimensions, phase evidence, and duplicate status. Confirm the phase convention and ambiguous filenames and inspect a stratified sample with a colposcopy reviewer.
2. Use a reproducible rule to select post-acetic-acid views. Check for artifacts such as camera overlays and maintain the original 640 × 480 frames when comparing crop and resize options. Keep every view from a patient in one partition.
3. Plan stratified patient-grouped validation, calibration, and testing around the available patient counts. The concept note’s 10% calibration and 15% test allocations would yield approximately 12 and 18 abnormal patients, respectively, before exclusions. That limits precision and warrants patient-level intervals and a comparison with grouped cross-validation for development.
4. If histopathology-defined CIN2+ becomes a requirement, source a cohort with patient-linked biopsy outcomes and enough confirmed cases in both classes. IARC lists 200 cases and 913 colposcopy images under an access request and data-use agreement. Verify available outcome completeness after obtaining access. [IARC Cervical Cancer Image Bank](https://screening.iarc.fr/cervicalimagebank.php?lang=1)
