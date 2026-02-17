# Myanmar Word List Generator

This project generates a cleaned frequency list of Myanmar words by processing text data from Wikipedia and OpenSLR using a Part-of-Speech (POS) tagging model.

## Overview

The goal of this project is to create a comprehensive list of Myanmar words along with their frequencies. It achieves this by:
1.  Extracting text from the Myanmar Wikipedia dataset.
2.  Extracting text from the OpenSLR Myanmar speech corpus.
3.  Using a pre-trained Deep Learning model (`chuuhtetnaing/myanmar-pos-model`) to perform Part-of-Speech tagging.
4.  Filtering out unwanted tags (like punctuation, numbers, and foreign words).
5.  Aggregating word counts to produce a final frequency CSV file.

## Prerequisites

The notebook requires the following Python libraries:
- `tensorflow`
- `torch`
- `torchvision`
- `transformers`
- `datasets`
- `pandas`
- `tqdm`

## Pipeline Steps

### 1. Model Loading
The project uses the Hugging Face `transformers` library to load the `chuuhtetnaing/myanmar-pos-model` for token classification.

### 2. Data Sources
- **Wikipedia:** The `wikimedia/wikipedia` (subset `20231101.my`) dataset is used. The first 10,000 records are processed.
- **OpenSLR:** A TSV file containing sentences from the OpenSLR Myanmar dataset is downloaded and processed.

### 3. Processing
- Text is cleaned (removing newlines).
- The POS model tags each word in the sentences.
- Adjacent tokens with the same tag are merged using a custom helper function.
- Words with the following tags are **excluded**:
    - `fw` (Foreign Word)
    - `num` (Number)
    - `sb` (Sentence Break/Punctuation)
    - `punc` (Punctuation)
    - `tn` (Tone mark?)
    - `None` (Unclassified)

### 4. Weighting
The OpenSLR vocabulary is oversampled (multiplied by 50) before being merged with the Wikipedia vocabulary to give it higher weight or ensure its representation.

### 5. Output
The final output is a CSV file named `myanmar_word_list_cleaned.csv` with two columns:
- `word`: The Myanmar word.
- `frequency`: The occurrence count of the word in the processed dataset.

## Output File

- **File Name:** `myanmar_word_list_cleaned.csv`
- **Format:** CSV
- **Columns:**
    - `word`
    - `frequency`

## Usage

Run the Jupyter Notebook `myanmar_words_list.ipynb` to execute the pipeline and generate the CSV file.

## Special Thanks

- [Myanmar Language Dataset Collection](https://github.com/chuuhtetnaing/myanmar-language-dataset-collection)
