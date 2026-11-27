# _Sideroxydans_ sp. CL21 — ESM-2 Protein Embedding Prototype

An exploratory computational biology prototype applying Meta's **ESM-2** protein language model (`facebook/esm2_t6_8M_UR50D`) to analyze iron-oxidation pathway proteins and prospective activity markers in the facultative iron-oxidizing bacterium **_Sideroxydans_ sp. CL21**.

## Project Overview

Recent transcriptomic work by Hoover et al. (2025) demonstrated that canonical outer-membrane iron oxidases (_cyc2_ and _mtoA_) remain constitutively expressed in _Sideroxydans_ sp. CL21 even when cells are not actively oxidizing iron, whereas periplasmic and inner-membrane electron carriers—specifically the **`ircABCD`** cluster and **`mtoD`**—are significantly upregulated only when iron-oxidation capability is active.

This prototype explores zero-shot protein language model representations (ESM-2 embeddings) across key electron-transfer modules in the _Sideroxydans_ sp. CL21 reference proteome (`GCF_902459525.1`) as a foundation for:

1. **Remote homolog discovery** of divergent `ircABCD` clusters in wetland/peatland metagenomes beyond standard BLAST sequence-similarity thresholds.
2. **Functional characterization** of the hypothetical inner-membrane protein `IrcC` (`WP_283744493.1`).
3. **Multi-gene iron-oxidation activity modeling** combining standby oxidase expression with inducible carrier expression (`PRJNA1216980`).

## Key Pathway Targets Analyzed (`GCF_902459525.1`)

- **Inducible `ircABCD` Cluster:** `WP_283744491.1` (`IrcA`, diheme cytochrome _c_), `WP_283744492.1` (`IrcB`, monoheme cytochrome _c_), `WP_283744493.1` (`IrcC`, hypothetical inner-membrane protein), `WP_283744494.1` (`IrcD`, cytochrome _b561_)
- **Inducible / Periplasmic Electron Carriers:** `WP_283743088.1` (`MtoD`), `WP_283743091.1` (`CymA`/`ImoA`)
- **Constitutive / Standby Outer-Membrane Modules:** `WP_283743089.1` (`MtoA` copy 1), `WP_283743090.1` (`MtoB`), `WP_283743965.1` (`MtoA` copy 2), `WP_283743966.1` (`MtoB`-like porin), `WP_502958708.1` (`PCC3` multiheme cytochrome _c_)

## Repository Files

- [`sideroxydans-cl21-esm2-prototype.ipynb`](sideroxydans-cl21-esm2-prototype.ipynb): Google Colab / Jupyter Notebook implementation.
- [`sideroxydans_cl21_esm2_final.png`](sideroxydans_cl21_esm2_final.png): Final generated 2-panel visualization.

## Results

![ESM-2 Functional Embedding Analysis of Sideroxydans sp. CL21](sideroxydans_cl21_esm2_final.png)

## Quick Start

1. Open `sideroxydans_cl21_esm2.ipynb` in Google Colab or a local Jupyter environment (runs on standard CPU; no GPU required).
2. Install dependencies:
   ```bash
   pip install transformers torch biopython scikit-learn matplotlib seaborn requests
   ```
3. Run all cells to automatically fetch `GCF_902459525.1` from the NCBI Datasets API, compute ESM-2 embeddings, and reproduce `sideroxydans_cl21_esm2_final.png`.

## References & Data Sources

- **Primary Publication:** Hoover, R. L., Küsel, K., & Chan, C. S. (2025). An organotrophic _Sideroxydans_ reveals potential iron oxidation marker genes. _Applied and Environmental Microbiology_, 91(9), e00395-25. https://doi.org/10.1128/aem.00395-25
- **Reference Genome Assembly:** NCBI RefSeq `GCF_902459525.1` (_Sideroxydans_ sp. CL21)
- **Transcriptomic Dataset:** NCBI BioProject `PRJNA1216980`

## Disclaimer

This repository presents an exploratory computational research prototype developed to investigate sequence-embedding representations of iron-oxidation pathway components. Findings are preliminary and intended to support collaborative computational and experimental validation.
