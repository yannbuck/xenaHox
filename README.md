# Patterns of conservation and loss of Hox genes in the xenacoelomorph lineage since divergence from the last common bilaterian ancestor
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19206082.svg)](https://doi.org/10.5281/zenodo.19206082)


Hox genes are central to antero-posterior patterning across Bilateria, yet their diversity in Xenacoelomorpha – which features a simpler Hox complement compared to most other bilaterians – remains poorly characterized. Using the broadest taxonomic coverage of xenacoelomorphs to date, we were able to establish baseline complements for acoelomorph and xenoturbellid Hox, ParaHox and extended Hox genes, which were compared to existing references in other bilaterians and _N. vectensis_. In addition to the 60 aa homeodomain, we annotated motif content across Xenacoelomorpha and our reference set to assess the relationship between xenacoelomorph and other bilaterian Hox genes.

We recovered strong support for xenacoelomorph antHox as homologous to bilaterian Hox1, but poor support for central and posterior Hox genes. The heavy conservation of Hox homeodomain and motif content shared between both groups suggests substantial retention of ancestral bilaterian features, while lineage-specific variation indicates that both gene divergence and loss shaped extant xenacoelomorph HOX-L content.


<img width="500" alt="FigXenoBauplan" src="https://github.com/user-attachments/assets/658c30b2-1b1a-4c3d-82d7-300cde37f80b" />

<sub>_Fig. Body-plan diversity in Xenacoelomorpha. Acoela, Nemertodermatida, Xenoturbella. A. Haploposthia rubropunctata, B. Aphanostoma virescens, C. Mecynostomum sp-14, D. Faerlea glomerata, E. Paratomella rubra, F. Nemertoderma westbladi, G. Xenoturbella profunda. Statocyst (st), double statocyst (dst), eggs/oocytes (e), rhabdocytes (rh), frontal organ (fo), testes (t), seminal bursa (sb), bursal nozzle (bn). Xenacoelomorphs lack a coelom, central nervous system (CNS), circulatory and excretory system._</sub>
## `scripts and commands`

Scripts written by JFRyan.

- `get_upstream_downstream.py`: extracts the 20 aa N- and C-terminal sequences flanking the homeodomain
- `pad.pl`: appends randomized characters to meet the MEME length requirement
- `no_gaps.py`: removes gaps from aligned sequences

## `seq`

60 aa HOX-L alignment and HOX-L long-ORF peptide output.

- `HOXL_HD_60aa.fa`, `HOXL_full_sequences.fa`, `HOXL_motifs.fa`
- `flanking_regions`: 20 aa N- and C-terminal sequences flanking the homeodomain (original, and padded with randomized characters for MEME)
- `motifs`: HOX-L motif annotations (M1–M16)

## `trees`

- `IQ-TREE output`

## Citation/data availability 

Buckenmeyer A, Abalde S, Ryan JF, Jondelius U. Patterns of conservation and loss of Hox genes in the xenacoelomorph lineage since divergence from the last common bilaterian ancestor. _Genome Biology and Evolution_ (2026), evag094. https://doi.org/10.1093/gbe/evag094

Available via [Zenodo](https://zenodo.org/records/19206082).
