# ASR

This repository contains the ASR evaluation and preprocessing pipeline used for dysarthric speech conversion experiments.

## Overview

* The English base model for healthy-to-dysarthric conversion was trained using the UASpeech dataset.
* The model was further fine-tuned using the EasyCall dataset.

## Repository Structure

### `Preprocessing/`

This folder contains preprocessing scripts and feature extraction pipelines for:

* Healthy speech PPG extraction
* Healthy speech prosody extraction
* Dysarthric speech prosody extraction
* Dysarthric mel-spectrogram extraction
* Commands dataset PPG, Prosody and generated mels

These components are used to train the model and evaluate on ASR downstream task.

---

### `ASR Evaluation/`

This folder contains Whisper fine-tuning and speaker-wise evaluation for all three experimental conditions.

The three conditions are:

* Evaluation on baseline ASR
* Using only real dysarthric data 
* Using real and synthetic dysarthric data

### Datasets Needed
* UASpeech Dataset
* EasyCall Corpus
* Commands dataset
* MLCommond multilingual Italian Dataset
