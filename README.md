# Dyslexia Cortical Thickness Classification

This repository contains the Google Colab notebook used to analyze cortical thickness features extracted from structural MRI datasets for a dyslexia classification study.

## File

- `dyslexia_cortical_thickness_classification.ipynb`  
  This notebook was used to calculate the cortical thickness ratio, run statistical tests, train logistic regression classifiers, and generate model performance results.

## Workflow

Cortical thickness values were first extracted from selected left-hemisphere reading and language regions, including the pars triangularis, fusiform gyrus, and insula. These values were then used to calculate a network-based cortical thickness ratio.

The notebook performed Mann-Whitney U tests to compare dyslexic and typically developing participants, trained logistic regression models for classification, and generated confusion matrix, sensitivity, specificity, balanced accuracy, and ROC-AUC results.

## Purpose

The goal of this analysis was to test whether a network-based cortical thickness ratio could distinguish dyslexic participants from typically developing participants more effectively than single-region cortical thickness measurements.
