# Peptide cloning using primer-based insertion

Here, we provide example protocols to generate peptide substrate plasmids using the pETSG-Avi backbone. For each of these, standard molecular biology reagents and equipment can be used, but we have provided the enzymes and reagents we have used to generate existing plasmids in Table 1. Existing plasmids available on Addgene are provided in Table 2.

## Peptide Insert Design

For individual phosphosites, the surrounding –6 to +6 of the residue of interest are selected to generate the 13-mer peptide sequence. The 13-mer peptide sequence is reverse translated using default E. coli codon usage tables to ensure sufficient production in E. coli (See notes for tools we recommend). Two single strand complementary oligonucleotides are then designed from the resulting nucleotide sequence to create the DNA fragment insert through oligo annealing. The forward oligonucleotide consists of a BamHI overhang site (GATCC), nucleotide sequence, and terminal cytosine and the reverse oligonucleotide is the XhoI overhang site (TCGAG), nucleotide sequence, and terminal guanine. See Table 3 for existing examples.  

## Backbone Digestion and Cleanup

Any of the plasmids provided in Table 2 can serve as backbones to insert new peptides. Digest the backbone plasmid with BamHI and XhoI according to manufacturer’s protocols. We recommend a minimum of 30 min at 37 °C followed by heat inactivation at 65 °C for 20 min. After digestion, use a PCR cleanup kit to remove the small (<100bp) DNA fragments. 

## Oligonucleotide Annealing

Annealing reactions were produced by mixing together 1uL each of the forward and reverse oligonucleotides (100 uM) in 48 µL of annealing buffer (10mM Tris-Cl, 1mM EDTA, 50mM NaCl; pH 8). Using a thermocycler, the annealing reaction went through 1 cycle at 95°C for 5 min, followed by 70, 1-min cycles, decreasing the temperature by 1°C for every cycle.

## Ligation and Transformation

Ligation was performed using T4 DNA Ligase, with incubation overnight at 16 °C, followed by heat inactivation at 65 °C for 10 min using a 1:5 backbone:insert ratio. Afterwards, 5µL of ligated product was added to 25 µL of DH5a cells, followed by plating on a LB + Carbenicillin (100µg/mL) petri dish, and incubation at 37 °C overnight.

## Verifying Peptide Inserts

Inserts are verified by DNA sequencing using the primer: 5'- GTCGACGGCGCTATTCAGATC -3'. 

## Tips and Tricks
- We recommend using a PCR cleanup kit for isolating the backbone because of the small size of fragments being replaced. Gel electrophoresis can be performed instead, but we have not observed notable differences.  
- We recommend doing an overnight ligation protocol instead of common short (10min) room temperature versions because this performs better for the small insert sizes used here. 
- In the ligation steps, we highly recommend a 1:5 (backbone:insert) molar ratio as the starting point when setting up reactions to ensure an adequate number of successful colonies during transformation. 
- For the peptide insert design, we have successfully used both the built-in reverse translation tool in Snapgene and the Sequence Manipulation Suite v2 (SMS2) online tool (https://www.bioinformatics.org/sms2/rev_trans.html) using the default E. coli codon usage tables.

# Table 1: Recommended Enzymes and Reagents

|Enzyme/Reagent|Catalog Number|
|:-:|:-:|
|BamHI-HF | NEB # R3136 |
|XhoI | NEB # R0146 |
| QIAquick PCR Purification Kit | Qiagen #28104 |
| T4 DNA Ligase | NEB # M0202 |
| Subcloning Efficiency™ DH5α Competent Cells | ThermoFisher #18265017|
| Carbenicillin | GoldBio # C-103-1 |
| LB |Sigma-Aldrich # L7658 |

# Table 2: Available Plasmids

| Plasmid Name |Phosphosite | Peptide Sequence |
|:-:|:-:|:-:|
| pETSG-Avi_PD1_Y248 | PD1_Y248 (UniProt_ID: Q15116) | VPEQTEYATIVFP |
| pETSG-Avi_HGS-Y216 | HGS_Y216 (UniProt_ID: O14964) | RVCEPCYEQLNRK |
| pETSG-Avi_HGS-Y216F | HGS_Y216F (UniProt_ID: O14964) | RVCEPCFEQLNRK |

# Table 3: Example Oligonucleotides

| Insert Name | Forward Oligo | Reverse Oligo |
|:-:|:-:|:-:|
| Peptide Name | 5'- BamHI overhang/ <mark>Peptide Nucleotide Sequence</mark> /C-3' | 5' - XhoI overhang/ <mark>Peptide Nucleotide Sequence</mark> /G - 3'|
| HGS-Y216 | 5’ -GATCC <mark>CGTGTTTGCGAGCCGTGTTATGAACAGCTGAACCGCAAA</mark> C – 3' | 5’ - TCGAG <mark>TTTGCGGTTCAGCTGTTCATAACACGGCTCGCAAACACG</mark> G – 3' |
| HGS-Y216F | 5’ -GATCC <mark>CGCGTGTGCGAACCGTGCTTTGAACAGCTGAACCGCAAA</mark> C – 3' | 5’ - TCGAG <mark>TTTGCGGTTCAGCTGTTCAAAGCACGGTTCGCACACGCG</mark> G – 3' |
