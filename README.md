#### Patterns of conservation and loss of Hox genes in xenacoelomorph lineage since divergence from last common bilaterian ancestor

###### Hox genes are central to antero-posterior patterning across Bilateria, yet their diversity in Xenacoelomorpha – which features a simpler Hox complement compared to most other bilaterians – remains poorly characterized. Using the broadest taxonomic coverage of xenacoelomorphs to date, we were able to establish baseline complements for acoelomorph and xenoturbellid Hox, ParaHox and extended Hox genes, which were compared to existing references in other bilaterians and *N. vectensis*. In addition to the 60 aa homeodomain, we annotated motif content across Xenacoelomorpha and our reference set to assess the relationship between xenacoelomorph and other bilaterian Hox genes. 

###### We recovered strong support for xenacoelomorph antHox as homologous to bilaterian Hox1, but poor support for central and posterior Hox genes. The heavy conservation of Hox homeodomain and motif content shared between both groups suggests substantial retention of ancestral bilaterian features, while lineage-specific variation indicates that both gene divergence and loss shaped extant xenacoelomorph HOX-L content.

<img width="500" alt="xenahox_promotional" src="https://github.com/user-attachments/assets/9e0901c0-4b4c-415d-89c8-d07f081c4589"/>

###### Image: Hox and ParaHox gene evolution within Xenacoelomorpha with photos of representatives of the Xenacoelomorpha clades on their respective branches. _Xenoturbella_ is about 10 mm in length, whereas the other species shown are 0.7-1.5 mm. All photos by Ulf Jondelius.

##### `scripts` (written by JFRyan) and commands
###### • `get_upstream_downstream.py` - extracts the 20 aa N- and C-terminal sequences flanking the HD. <br>• `pad.pl` - appends randomized chars for MEME length req. <br>• `no_gaps.py` - removes gaps from aligned seqs.

##### `seq` (60AA HOXL alignment, HOXL longorf peptide output)
###### • `HOXL_HD_60aa.fa`, `HOXL_full_sequences.fa`, `HOXL_motifs.fa`. <br>• `flanking_regions` - 20 aa N- and C-terminal sequences flanking HD (og and v. w/ randomized characters for MEME req.). <br>• `motifs` - HOXL motif annotations (M1-M16).

##### `trees` (IQTREE output)
###### **Citation:** Ariane Buckenmeyer, Samuel Abalde, Joseph F Ryan, Ulf Jondelius, Patterns of conservation and loss of Hox genes in xenacoelomorph lineage since divergence from last common bilaterian ancestor, Genome Biology and Evolution, 2026;, evag094, https://doi.org/10.1093/gbe/evag094

#### Data availability: 
- Available via [Zenodo](https://zenodo.org/records/19206082)

<img width="700" alt="FigMetazoa" src="https://github.com/user-attachments/assets/56343688-e52e-410a-a9ed-9ec5b94ab239" />

###### Image: Characterization of HOX-L diversity of Xenacoelomorpha as compared to Anthozoa and Nephrozoa (under the “Nephrozoa” hypothesis). Hox (antHox, centHox, postHox), ParaHox (Cdx, Gsx, Xlox/Pdx), and extended Hox (Gbx, Evx, Mox, Mnx, Ro) gene diversity across major metazoan lineages: _N. vectensis_, Xenacoelomorpha and Protostomia (Ecdysozoa and Spiralia). Blank spaces imply absence of a gene annotation at the time of this survey. Organization of Hox, ParaHox, extended Hox genes implies only presence, not clustering or order.


