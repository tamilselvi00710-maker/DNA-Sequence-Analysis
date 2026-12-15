# DNA Sequence Analysis

## Overview
This project implements a beginner-friendly Python sequence analysis pipeline using **Biopython** to inspect synthetic DNA sequences, verify reverse-complement and translation helpers, identify the longest open reading frame (ORF) across both strands, and export the results to CSV[cite: 1].

## Dataset & Project Files
- **Input FASTA:** `bio-sequences-sample.fasta` (`SYN_SEQ_01` through `SYN_SEQ_12`, 12 synthetic DNA sequences)[cite: 1, 2].
- **Notebook / Script:** Google Colab notebook (`.ipynb`) / Python script containing the analysis functions.
- **Output CSV:** `longest_orfs.csv` — summary metrics and longest ORF details per sequence[cite: 1].
- **Optional Chart:** `gc_content.png` — bar chart of GC percentage across all sequences[cite: 1].

## What the Toolkit Does
1. **Sequence Summary Table:** Parses the FASTA records with `Bio.SeqIO` and prints each sequence's ID, sequence length, and GC content percentage (`(G + C) / length * 100`)[cite: 1].
2. **Reverse Complement & Translation:** Uses `Bio.Seq.Seq` helpers to compute reverse complements and translate DNA sequences into amino acids using the standard genetic code[cite: 1].
3. **Longest ORF Detection (`ATG` to Stop Codon):** Scans both the `+` strand and `-` (reverse-complement) strand across all three reading frames for `ATG` start codons paired with an in-frame stop codon (`TAA`, `TAG`, `TGA`), selecting the longest ORF per sequence and saving the results to CSV[cite: 1].
4. **Optional Portfolio Upgrades:** Supports filtering by a minimum ORF length and plotting GC content across all sequences[cite: 1].

## Manual Verification of Core Functions
Verified `reverse_complement` and `translate` on two short test sequences before running on the full sample set[cite: 1]:
- **`ATGCGTAAATGA`**:
  - Reverse complement: `TCATTTACGCAT`
  - Translation: `MRK*`
- **`ATGGCCATTGTA`**:
  - Reverse complement: `TACAATGGCCAT`
  - Translation: `MAIV`

## How to Run (Google Colab)
1. Open the notebook in **Google Colab** and ensure access is set to **Anyone with the link can view**[cite: 1].
2. Install Biopython in the setup cell:
   ```python
   !pip install -q biopython
   ```
3. Upload `bio-sequences-sample.fasta` to the Colab session files pane[cite: 1, 2].
4. Run all cells in order to print the sequence table, run the hand-checked test cases, generate `longest_orfs.csv`, and (optionally) save `gc_content.png`[cite: 1].

## Key Findings / Notes
- *[Add 2–3 bullet points summarizing your output, e.g., GC% range across `SYN_SEQ_01`–`SYN_SEQ_12`, which strand/frame produced the longest ORF, or any rules from `START-HERE.html` you followed.]*
