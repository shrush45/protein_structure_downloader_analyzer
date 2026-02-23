# Protein Structure Downloader & Analyzer

## Overview

This project provides an automated pipeline to:

- Download protein 3D structures from the RCSB PDB database
- Parse and analyze structural properties
- Generate summary tables
- Visualize molecular characteristics

It is designed for structural bioinformatics workflows and exploratory protein analysis.

---

## Features

- Accepts:
  - Single PDB ID
  - Comma-separated IDs
  - Newline-separated IDs
  - File containing PDB IDs
- Automatically downloads `.pdb` files
- Skips re-downloading if file already exists
- Extracts:
  - Chain count
  - Standard amino acid residues
  - Sequence
  - Molecular weight (Da)
- Stores results in structured DataFrame
- Generates visualization plots

---

## Project Structure
