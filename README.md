# Shannon Text Generator – Natural Language Imitation (Fall 2025)

The task is to have a Shannon-type text generator that compares and imitates writing styles of
Jane Austen, Mark Twain, and Arthur Conan Doyle based on character- and word-level statistics.

## Project Overview

Part 1 – Preprocessing
Part 2 – Statistical Analysis (character / word / sentence statistics)
Part 3 – Text Generation Engine (`generator.py`)
Part 4 – Command-Line Interface (`shannon_gen.py`)

All the parts have been deployed and tested successfully.

## Setup Instructions

### Create a virtual environment
python3 -m venv .venv
source .venv/bin/activate     # on Linux/Mac
 or
.venv\Scripts\activate        # on Windows

## Install dependencies
pip install -r requirements.txt

## How to Run
Analyze and build frequency tables

python shannon_gen.py analyze --author austen --file austen_pride_prejudice.txt

python shannon_gen.py analyze --author twain --file twain_tom_sawyer.txt

python shannon_gen.py analyze --author doyle --file doyle_sherlock_holmes.txt

## Generate text samples

### Character-level generation
python shannon_gen.py generate --author austen --level "char -2" --length 100

### Word-level generation
python shannon_gen.py generate --author twain --level "word -3" --sentences 5

### With anchor words
python shannon_gen.py generate --author doyle --level "word -2" --sentences 3 --anchors "elementary,Watson,deduce"

## Compare approximation levels
python shannon_gen.py compare --author austen

## Blend two authors (bonus)
python shannon_gen.py blend --authors "austen,twain" --level word-2 --sentences 3

To execute all level samples:
python make_samples.py

## Bonus: Reports & Visualizations

### Build Analysis Reports

Generate all summary outputs (JSON, CSV, TXT, samples):

python build_reports.py

This generates:

"shannon_analysis_report.json" — author-based summary statistics
"model_comparison.csv" — level-based entropy/perplexity
"generated_samples.txt" — representative samples by all levels

"style_examples.json" — brief examples by author/style

### Blend & Creative Samples
python shannon_gen.py blend --authors "austen,twain" --level word-2 --sentences 3 --out samples/blend_austen_twain_word2.txt
python shannon_gen.py blend --authors "austen,doyle" --level word-3 --sentences 3 --out samples/blend_austen_doyle_word3.txt

These will be in samples/.

Generate Visual Plots
Zipf's Law Plots
python plot_zipf.py

Output:
images/zipf_austen_word1.png, zipf_twain_word1.png, zipf_doyle_word1.png

Entropy Comparison Chart
python plot_entropy.py

Output:
images/entropy_comparison.png

## Folder Structure
```text
text_stats/
│
├── analyze.py
├── build_reports.py
├── generator.py
├── info_theory.py
├── make_samples.py
├── plot_zipf.py
├── plot_entropy.py
├── shannon_gen.py
├── starter_preprocess.py
├── requirements.txt
├── README.md
│
├── austen_pride_prejudice.txt
├── twain_tom_sawyer.txt
├── doyle_sherlock_holmes.txt
│
├── assignment3_grading_tester.py
│
├── output/
│   ├── austen/
│   ├── doyle/
│   ├── twain/
│
├── samples/ # all samples
│
├── images/
│   ├── zipf_austen_word1.png
│   ├── zipf_twain_word1.png
│   ├── zipf_doyle_word1.png
│   ├── entropy_comparison.png
│
├── generated_samples.txt
├── shannon_analysis_report.json
├── model_comparison.csv
├── style_examples.json

│


