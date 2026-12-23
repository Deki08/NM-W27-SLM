# Dzongkha Transcript Review Assistant

NoMind Internship Winter 27 project for identifying Dzongkha transcripts that are most likely to require human review.

## Overview

This repository contains the initial data preparation and analysis work for a reviewer-support assistant. The goal is to score reviewed Dzongkha transcripts by risk so reviewers can prioritise the transcripts most likely to contain errors.

The assistant is intended to support, not replace, human judgement. It does not decide transcript acceptance, contributor pay, or final review outcomes.

## Project Objective

Build a lightweight and explainable system that combines transcript-quality signals into a single risk score. The first version focuses on text-based features derived from Dzongkha syllables. Audio and ASR-based signals will be evaluated later only if they improve review performance.

The primary evaluation metric is **recall at 20%**: when reviewers inspect the highest-risk 20% of transcripts, the system should recover as many true corrections as possible.

## Current Status

**Week 1 is complete.** The project has completed the data-understanding and preparation phase.

### Week 1 Deliverables

- Reviewed and inspected transcript-pair data.
- Selected modelling fields, including clip IDs, original text, final text, review status, contributor information, and clip metadata.
- Normalised Dzongkha transcript text.
- Implemented an initial syllable splitter using the Dzongkha tsheg delimiter.
- Calculated edit distance and syllable error rate (SER) between original and final reviewed text.
- Created preliminary correction labels using the project rule of more than 5% changed syllables.
- Investigated label mismatches and high-SER records.
- Sampled 100 corrected transcripts for manual mistake-type analysis.
- Created grouped train, validation, and test splits to reduce data leakage between related clips.
- Exported cleaned Week 1 datasets and split files from the notebook workflow.

## Methodology

The planned system combines three categories of signals:

| Signal | Purpose | Status |
| --- | --- | --- |
| Text signal | Detect unlikely Dzongkha syllables and syllable sequences | Planned for Week 2 |
| Audio signal | Compare transcript text with ASR output or alignment scores | Planned for Week 3 |
| Risk model | Combine features into a prioritised review score | Planned for Week 4 |

The baseline approach will favour simple, interpretable models before introducing more complex methods. This keeps the workflow easier to debug, explain, and hand over.

## Roadmap

| Week | Status | Focus | Expected Output |
| --- | --- | --- | --- |
| 1 | Complete | Understand and prepare the data | Clean dataset, SER labels, grouped splits, and mistake summary |
| 2 | Next | Build the language-model baseline | Transcript scoring script with highlighted unlikely syllables |
| 3 | Planned | Evaluate the audio signal | Comparison of text-only scoring against text plus ASR |
| 4 | Planned | Train the risk model | Logistic regression baseline, boosted-tree comparison, and test results |
| 5 | Planned | Build reviewer-facing demo | API or demo returning transcript risk score and highlighted syllables |
| 6 | Planned | Trial and handover | Trial results, setup notes, final code, and presentation |

## Repository Structure

| File | Description |
| --- | --- |
| `week1.ipynb` | Week 1 notebook for data understanding, cleaning, SER calculation, and split preparation |
| `Dzongkha_transcript_review.ipynb` | Main transcript review analysis notebook, including mistake analysis and export workflow |

Generated datasets and local outputs are not committed to this repository.

## Next Steps

Week 2 should begin with a syllable n-gram language model trained only on the Week 1 training split. Model order and smoothing choices should be compared on validation data before the held-out test set is used.

Key priorities for the next phase:

- Build a reproducible transcript-scoring script.
- Compare n-gram orders from 2 to 5.
- Record each experiment with its data version, settings, and result.
- Keep the test split untouched until the final evaluation.

## Project Constraints

- Dzongkha syllables are the core modelling unit because Dzongkha uses the tsheg (`་`) as a natural syllable boundary.
- Train, validation, and test data must remain separated to avoid leakage.
- Artificial mistakes may be useful for training, but final evaluation should use real reviewed corrections.
- The tool is for reviewer support only and must not be used to make automated acceptance or payment decisions.
