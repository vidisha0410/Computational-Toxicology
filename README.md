# Computational Toxicology & QSAR Pipeline

## Progress Log
- **Day 1:** Set up Google Colab with RDKit and data science libraries, validated/canonicalized SMILES strings, filtered invalid structures, computed physicochemical descriptors (`MolWt`, `LogP`, `TPSA`, `HBD`, `HBA`), and generated 2D structure grids.
- **Day 2:** Developed a molecular similarity analysis workflow using RDKit, Morgan fingerprints, Tanimoto similarity, Python loops, and Matplotlib heatmaps to compare drug molecules.
-**Day 3** – Molecular Data Cleaning and Curation,Standardized molecular structures using RDKit, removed invalid SMILES and duplicates, and curated 6,505 compounds for mutagenicity prediction
-**Day 4** : Implemented Bemis–Murcko scaffold-based train-test splitting using RDKit to prevent scaffold overlap,Performed applicability domain analysis using Morgan fingerprints and Tanimoto similarity with a cutoff of 0.30.
