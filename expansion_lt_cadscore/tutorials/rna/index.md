# Introduction

In this short tutorial, we demonstrate how to use [CAD-score-LT](https://www.voronota.com/expansion_lt_cadscore/) to compare RNA conformations.

We will analyze two alternative conformations of a monomeric RNA from PDB entry [8UO6](https://www.rcsb.org/structure/8UO6).

# Preparations

## Software

We will use the command-line version of CAD-score-LT.
Following the [quick install guide](https://www.voronota.com/expansion_lt_cadscore/#quickest-install-guide), run the following commands:

```bash
wget 'https://github.com/kliment-olechnovic/voronota/releases/download/v1.29.4816/cosmopolitan_cadscore-lt_v0.9.196.exe'
mv cosmopolitan_cadscore-lt_v0.9.196.exe cadscore-lt
chmod +x cadscore-lt
```
We now have a `cadscore-lt` executable. To check that it works, display the help message:

```bash
./cadscore-lt --help
```

## Data

Download and decompress the structure files for the two alternative conformations of monomeric RNA from PDB entry [8UO6](https://www.rcsb.org/structure/8UO6):

```bash
wget 'https://files.rcsb.org/download/8UO6-assembly1.cif.gz'
wget 'https://files.rcsb.org/download/8UO6-assembly2.cif.gz'
gunzip *.gz
```

Download the reference sequence as well to ensure consistent residue numbering across the two conformations:

```bash
wget -O '8UO6.fasta' 'https://www.rcsb.org/fasta/entry/8UO6'
```

We now have two structure files and one sequence file:

```
8UO6-assembly1.cif
8UO6-assembly2.cif
8UO6.fasta
```

The two structures, aligned for visualization, are shown below:

![8UO6-assembly1 and 8UO6-assembly2](img_input_structures.png)

# Global scoring

We begin with a basic comparison, ensuring consistent residue numbering and chain naming based on the reference sequence and stoichiometry.
For the first comparison, use `8UO6-assembly1.cif` as the target and `8UO6-assembly2.cif` as the model:


```bash
./cadscore-lt \
  -t 8UO6-assembly1.cif -m 8UO6-assembly2.cif \
  --reference-sequences-file 8UO6.fasta \
  --reference-stoichiometry 1 \
| column -t
```

```
target              model               t_id  m_id  residue_residue_cadscore  renaming_of_model_chains
8UO6-assembly1.cif  8UO6-assembly2.cif  0     1     0.903171                  .
```

To perform an all-vs-all comparison in both directions, provide multiple models without specifying a target:

```bash
./cadscore-lt \
  --models 8UO6-assembly1.cif 8UO6-assembly2.cif \
  --reference-sequences-file 8UO6.fasta \
  --reference-stoichiometry 1 \
| column -t
```

```
target              model               t_id  m_id  residue_residue_cadscore  renaming_of_model_chains
8UO6-assembly2.cif  8UO6-assembly1.cif  1     0     0.909675                  .
8UO6-assembly1.cif  8UO6-assembly2.cif  0     1     0.903171                  .
```

We can also compare atom-atom contact areas in addition to the default residue-residue contact areas and report identity percentages for atoms, residues, and chains between the input structures:

```bash
./cadscore-lt \
  --models 8UO6-assembly1.cif 8UO6-assembly2.cif \
  --scoring-levels residue atom \
  --reference-sequences-file 8UO6.fasta \
  --reference-stoichiometry 1 \
  --output-with-identities \
| column -t
```

```
target              model               t_id  m_id  residue_residue_cadscore  atom_atom_cadscore  renaming_of_model_chains  identity_of_residues  identity_of_atoms  identity_of_chains
8UO6-assembly2.cif  8UO6-assembly1.cif  1     0     0.909675                  0.686335            .                         100                   100                100
8UO6-assembly1.cif  8UO6-assembly2.cif  0     1     0.903171                  0.686517            .                         100                   100                100
```

We can restrict the scope of the assessment by selecting contacts using the [CAD-score-LT filtering (selection) system](https://www.voronota.com/expansion_lt_cadscore/#filtering-selection-system).
For example, let us assess only contacts between base pairs:

```bash
./cadscore-lt \
  --models 8UO6-assembly1.cif 8UO6-assembly2.cif \
  --scoring-levels residue atom \
  --subselect-contacts '[-min-sep 1 -atom1 [-nucleic-sidechain] -atom2 [-nucleic-sidechain]]' \
  --reference-sequences-file 8UO6.fasta \
  --reference-stoichiometry 1 \
  --output-with-identities \
| column -t
```

```
target              model               t_id  m_id  residue_residue_cadscore  atom_atom_cadscore  renaming_of_model_chains  identity_of_residues  identity_of_atoms  identity_of_chains
8UO6-assembly1.cif  8UO6-assembly2.cif  0     1     0.886765                  0.670863            .                         100                   100                100
8UO6-assembly2.cif  8UO6-assembly1.cif  1     0     0.873989                  0.662268            .                         100                   100                100
```

Additional options allow us to:

* save the sequence alignments used to renumber residues in the structures before comparison;

* create an output directory containing detailed results, including a list of all input files, a chain renaming log, the saved sequence alignments, and a table of global scores.

```bash
./cadscore-lt \
  --models 8UO6-assembly1.cif 8UO6-assembly2.cif \
  --scoring-levels residue atom \
  --subselect-contacts '[-min-sep 1 -atom1 [-nucleic-sidechain] -atom2 [-nucleic-sidechain]]' \
  --reference-sequences-file 8UO6.fasta \
  --reference-stoichiometry 1 \
  --output-with-identities \
  --save-sequence-alignments \
  --output-dir './output_details' \
| column -t
```

# Basic residue-level local scoring

To request local scoring, specify the desired output formats (any of `table`, `pdb`, `mmcif`, `contactmap`, `graphics-pymol`, and `graphics-chimera`)
and output levels (any of `atom`, `residue`, and `chain`).

First, let us generate basic residue-level local scoring results:

```bash
./cadscore-lt \
  --models 8UO6-assembly1.cif 8UO6-assembly2.cif \
  --scoring-levels residue atom \
  --subselect-contacts '[-min-sep 1 -atom1 [-nucleic-sidechain] -atom2 [-nucleic-sidechain]]' \
  --reference-sequences-file 8UO6.fasta \
  --reference-stoichiometry 1 \
  --output-with-identities \
  --output-dir './output_with_local_scores_basic' \
  --local-output-formats table pdb \
  --local-output-levels residue \
| column -t
```

The global scoring output provides the assigned target IDs (`t_id`) and model IDs (`m_id`), which are used to construct the filenames of the local scoring results:

```
target              model               t_id  m_id  residue_residue_cadscore  atom_atom_cadscore  renaming_of_model_chains  identity_of_residues  identity_of_atoms  identity_of_chains
8UO6-assembly1.cif  8UO6-assembly2.cif  0     1     0.886765                  0.670863            .                         100                   100                100
8UO6-assembly2.cif  8UO6-assembly1.cif  1     0     0.873989                  0.662268            .                         100                   100                100
```

Using these IDs, we can locate and inspect the local scoring files for each target-model comparison.

Let us start with the per-contact scores:

```bash
cat "./output_with_local_scores_basic/local_scores/t0m1/t0m1_cadscores_residue_residue.tsv" \
| column -t \
| head -15
```

```
id1_chain  id1_rnum  id1_icode  id1_rname  id2_chain  id2_rnum  id2_icode  id2_rname  cadscore
A          1         .          .          A          2         .          .          0.810104
A          1         .          .          A          129       .          .          -1
A          1         .          .          A          130       .          .          0.917931
A          1         .          .          A          131       .          .          0.942793
A          2         .          .          A          3         .          .          0.923409
A          2         .          .          A          128       .          .          -1
A          2         .          .          A          129       .          .          0.896197
A          2         .          .          A          130       .          .          0.331587
A          3         .          .          A          4         .          .          0.997302
A          3         .          .          A          127       .          .          -1
A          3         .          .          A          128       .          .          0.916077
A          3         .          .          A          129       .          .          0.838701
A          4         .          .          A          5         .          .          0.887438
A          4         .          .          A          127       .          .          0.966201
```

Contacts with a `cadscore` value of `-1` are present in the model but absent from the target and are therefore not assessed.

Next, inspect the local scores summarized for each residue:

```bash
cat "./output_with_local_scores_basic/local_scores/t0m1/t0m1_cadscores_residue_residue_summarized_per_residue.tsv" \
| column -t \
| head -20
```

```
chain  rnum  icode  rname  cadscore
A      1     .      .      0.89286
A      2     .      .      0.785422
A      3     .      .      0.922511
A      4     .      .      0.930525
A      5     .      .      0.954365
A      6     .      .      0.958564
A      7     .      .      0.973582
A      8     .      .      0.966374
A      9     .      .      0.884869
A      10    .      .      0.935315
A      11    .      .      0.873742
A      12    .      .      0.902164
A      13    .      .      0.958031
A      14    .      .      0.974856
A      15    .      .      0.989301
A      16    .      .      -1
A      18    .      .      0.961203
A      19    .      .      0.978587
A      20    .      .      0.85544
```

Residues with a `cadscore` value of `-1` have contact areas in the model but not in the target and are therefore not assessed.

We can now visualize the target structure colored according to the per-residue local scores. Open the corresponding PDB file in PyMOL:

```bash
pymol "./output_with_local_scores_basic/local_scores/t0m1/t0m1_cadscores_residue_residue_summarized_per_residue_on_target.pdb"
```

In PyMOL, color the structure by its B-factors, which have been set to the per-residue CAD-score values:

```
spectrum b, red_white_blue, minimum=0, maximum=1
```

The resulting visualization should look similar to the following:

![target structure colored by the local scores summarized per-residue](img_rr_on_target.png)

Similarly, we can visualize the model structure colored according to the per-residue local scores. Open the corresponding PDB file in PyMOL:

```bash
pymol "./output_with_local_scores_basic/local_scores/t0m1/t0m1_cadscores_residue_residue_summarized_per_residue_on_model.pdb"
```

In PyMOL, color the model structure by its B-factors. Some residues in the model may not have been assessed. These residues are assigned an occupancy of 0 and can be colored gray:

```
spectrum b, red_white_blue, minimum=0, maximum=1
color gray, (q=0)
```

The resulting model visualization should look similar to the following:

![model structure colored by the local scores summarized per-residue](img_rr_on_model.png)


# Focused scoring

The basic residue-level local scoring results can help us identify residues of interest for more focused global and local scoring.

For example, let us focus on contacts involving the side chains of residues 77 to 84, calculate atom-level local scores, and generate visualizations:

```bash
./cadscore-lt \
  --models 8UO6-assembly1.cif 8UO6-assembly2.cif \
  --scoring-levels residue atom \
  --subselect-contacts '[-min-sep 1 -atom1 [-nucleic-sidechain -rnum 77:84] -atom2 []]' \
  --reference-sequences-file 8UO6.fasta \
  --reference-stoichiometry 1 \
  --output-with-identities \
  --output-dir './output_with_local_scores_focused' \
  --local-output-formats table pdb contactmap graphics-pymol \
  --local-output-levels atom residue \
| column -t
```

```
target              model               t_id  m_id  residue_residue_cadscore  atom_atom_cadscore  renaming_of_model_chains  identity_of_residues  identity_of_atoms  identity_of_chains
8UO6-assembly2.cif  8UO6-assembly1.cif  1     0     0.731091                  0.489552            .                         100                   100                100
8UO6-assembly1.cif  8UO6-assembly2.cif  0     1     0.618974                  0.43155             .                         100                   100                100
```

Open the target structure in PyMOL:

```bash
pymol output_with_local_scores_focused/local_scores/t0m1/t0m1_cadscores_atom_atom_summarized_per_atom_on_target.pdb
```

Then color and display the scored atoms using the following PyMOL commands:

```
spectrum b, red_white_blue, minimum=0, maximum=1
color gray, (q=0)
hide cartoon
show ribbon
show sticks, byres (q>0)
```

The resulting atom-level visualization should look similar to the following:

![focused atom-level coloring of target structure](img_focused_atom_scores.png)

We can also visualize the selected contacts and their individual scores by running the generated PyMOL script:

```bash
pymol \
  output_with_local_scores_focused/local_scores/t0m1/t0m1_cadscores_atom_atom_summarized_per_atom_on_target.pdb \
  output_with_local_scores_focused/local_scores/t0m1/t0m1_cadscores_atom_atom_on_target.py
```

Then adjust the display of the atoms slightly:

```
color gray, (q=0)
color green, (q>0)
hide cartoon
show ribbon
show sticks, byres (q>0)
```

![focused colored atom-atom contacts on target structure](img_focused_contact_scores.png)

Finally, inspect the scores for individual atom-atom contacts:

```bash
cat "./output_with_local_scores_focused/local_scores/t0m1/t0m1_cadscores_atom_atom.tsv" \
| column -t \
| head -15
```

```
id1_chain  id1_rnum  id1_icode  id1_rname  id1_aname  id2_chain  id2_rnum  id2_icode  id2_rname  id2_aname  cadscore
A          75        .          .          C6         A          84        .          .          C6         0.744308
A          75        .          .          C6         A          84        .          .          N1         0.002439
A          75        .          .          C6         A          84        .          .          O6         0
A          75        .          .          N1         A          84        .          .          C6         0
A          75        .          .          N1         A          84        .          .          N1         0
A          75        .          .          N6         A          84        .          .          C6         0.813585
A          75        .          .          N6         A          84        .          .          O6         0.955468
A          76        .          .          C2         A          77        .          .          C4         0.175757
A          76        .          .          C2         A          77        .          .          C5         -1
A          76        .          .          C2         A          77        .          .          C8         0.849063
A          76        .          .          C2         A          77        .          .          N7         -1
A          76        .          .          C2         A          77        .          .          N9         0.916248
A          76        .          .          C2         A          84        .          .          C2         0.806839
A          76        .          .          C2         A          84        .          .          N1         0.523842
```
