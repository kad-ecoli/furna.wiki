# Documentation for all tab-separated tables available for download #

## [rna.tsv.gz](https://zhanggroup.org/furna/data/rna.tsv.gz) ##
All RNA entries in the FURNA database with the following columns:
1. 4-letter PDB ID
2. Chain ID (author assigned)
3. Length (number of nucleotides with experimentally determined coordinates)
4. Resolution ("NA" for NMR structures without resolution)
5. Comma-separated list of Rfam familues
6. RNAcentral entry
7. Comma-separated list of PubMed ID
8. EC number
9. Comma-separated list of GO terms (Molecular Function), excluding parent terms
10. Comma-separated list of GO terms (Biological Process), excluding parent terms
11. Comma-separated list of GO terms (Cellular Component), excluding parent terms
12. NCBI Taxonomy ID
13. Sequence for nucleotides with experimentally determined coordinates
14. Dot-bracket format secondary structure assigned by CSSR
15. Dot-bracket format secondary structure assigned by DSSR
16. Title of the full PDB structure
17. Name of the PDB chain

## [interaction.tsv.gz](https://zhanggroup.org/furna/data/interaction.tsv.gz) ##
All ligand-RNA interactions

## [dna.tsv.gz](https://zhanggroup.org/furna/data/dna.tsv.gz) ##
All DNAs that interact with RNAs

## [protein.tsv.gz](https://zhanggroup.org/furna/data/protein.tsv.gz) ##
All proteins that interact with RNAs

## [ligand.tsv.gz](https://zhanggroup.org/furna/data/ligand.tsv.gz) ##
All small molecule ligands (regular ligands and metal ions) that interact with RNAs

## [attract_fimo.tsv.gz](https://zhanggroup.org/furna/data/attract_fimo.tsv.gz) ##
Match to ATtRACT motifs for protein binding

## [parent.tsv.gz](https://zhanggroup.org/furna/data/parent.tsv.gz) ##
Full GO terms for each RNA, including the parent terms
1. 4-letter PDB ID
2. Chain ID (author assigned)
3. Comma-separated list of GO terms (Molecular Function), including parent terms
4. Comma-separated list of GO terms (Biological Process), including parent terms
5. Comma-separated list of GO terms (Cellular Component), including parent terms