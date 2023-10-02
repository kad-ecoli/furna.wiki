# Documentation for all tab-separated tables available for download #

## [rna.tsv.gz](https://zhanggroup.org/furna/data/rna.tsv.gz) ##
All RNA entries in the FURNA database with the following columns:
1. 4-letter PDB ID
2. Chain ID (author assigned)
3. Length (number of nucleotides with experimentally determined coordinates)
4. Resolution ("NA" for NMR structures without resolution)
5. Comma-separated list of Rfam familues
6. RNAcentral ID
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
1. 4-letter PDB ID
2. Chain ID (author assigned)

## [dna.tsv.gz](https://zhanggroup.org/furna/data/dna.tsv.gz) ##
All DNAs that interact with RNAs
1. 4-letter PDB ID
2. Chain ID (author assigned)
3. Length (number of nucleotides with experimentally determined coordinates)
4. NCBI Taxonomy ID
5. Sequence for amino acid residues with experimentally determined coordinates
6. Name of the PDB chain

## [protein.tsv.gz](https://zhanggroup.org/furna/data/protein.tsv.gz) ##
All proteins that interact with at least one RNA
1. 4-letter PDB ID
2. Chain ID (author assigned)
3. Length (number of amino acid residues with experimentally determined coordinates)
4. UniProt accession ID
5. EC number
6. Comma-separated list of GO terms (Molecular Function), excluding parent terms
7. Comma-separated list of GO terms (Biological Process), excluding parent terms
8. Comma-separated list of GO terms (Cellular Component), excluding parent terms
9. NCBI Taxonomy ID
10. Sequence for amino acid residues with experimentally determined coordinates
11. Name of the PDB chain

## [ligand.tsv.gz](https://zhanggroup.org/furna/data/ligand.tsv.gz) ##
All small molecules (regular ligands and metal ions) that interact with at least one RNA in FURNA
1. 3-letter Chemical Component Dictionary (CCD) ID used by the PDB database to uniquely identify a small molecule
2. Chemical formula of the small molecule
3. International Chemical Identifier (InChI)
4. InChIKey (hashed InChI)
5. Semicolon separated list of SMILES string
6. Name of the small molecule
7. ChEMBL ID
8. DrugBank ID
9. ZINC ID

## [attract_fimo.tsv.gz](https://zhanggroup.org/furna/data/attract_fimo.tsv.gz) ##
Match to ATtRACT motifs for protein binding
1. 4-letter PDB ID
2. Chain ID (author assigned)
3. First nucleotide for the matched motif. The nucleotide number is the position in the sequence for nucleotides with experimentally determined coordinates. This may be different from the residue sequence number in the mmCIF or PDB file.
4. Last nucleotide for the matched motif.
5. q-value of the sequence-motif match
6. The local region of the nucleotide sequence that matches the motif. Nucleotide U is converted to T.
7. ATtRACT motif ID.
8. Gene name of the RNA-binding protein for the motif.
9. Gene ID of the RNA-binding protein for the motif.
10. Semicolon separated list of PubMed ID for the citation of the motif. "PubMed ID is not available" if no citation is found.


## [parent.tsv.gz](https://zhanggroup.org/furna/data/parent.tsv.gz) ##
Full GO terms for each RNA, including the parent terms
1. 4-letter PDB ID
2. Chain ID (author assigned)
3. Comma-separated list of GO terms (Molecular Function), including parent terms
4. Comma-separated list of GO terms (Biological Process), including parent terms
5. Comma-separated list of GO terms (Cellular Component), including parent terms