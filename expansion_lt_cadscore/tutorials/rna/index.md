# Introduction

In this short tutorial we show how to use [CAD-score-LT](https://www.voronota.com/expansion_lt_cadscore/) to compare structural conformations of RNA.

We will analyze two alternative conformations of monomeric RNA from the PDB entry [8UO6](https://www.rcsb.org/structure/8UO6).

# Preparations

## Software

We will use the command line CAD-score-LT app.
Let us follow the [quick install guide](https://www.voronota.com/expansion_lt_cadscore/#quickest-install-guide) and run the following commands:

```bash
wget 'https://github.com/kliment-olechnovic/voronota/releases/download/v1.29.4816/cosmopolitan_cadscore-lt_v0.9.196.exe'
mv cosmopolitan_cadscore-lt_v0.9.196.exe cadscore-lt
chmod +x cadscore-lt
```
Now we have an executable `cadscore-lt`, lest us test that it works by requesting the help message:

```bash
./cadscore-lt --help
```

## Data

Let us sownload and unzip the two alternative conformations of monomeric RNA from the PDB entry [8UO6](https://www.rcsb.org/structure/8UO6):

```bash
wget 'https://files.rcsb.org/download/8UO6-assembly1.cif.gz'
wget 'https://files.rcsb.org/download/8UO6-assembly2.cif.gz'
gunzip *.gz
```

Let us also download the reference sequence to use to ensure the consistent numbering of two conformations:

```bash
wget -O '8UO6.fasta' 'https://www.rcsb.org/fasta/entry/8UO6'
```

Now we have two structure files and a sequence file:

```
8UO6-assembly1.cif
8UO6-assembly2.cif
8UO6.fasta
```

The structures (aligned for visualization) look like this:

![8UO6-assembly1 and 8UO6-assembly2](img_input_structures.png)

# Global scoring

Let us first run a basic comparison, but also ensuring that the the residues are renumbered and chain renamed consistently according to the reference sequence and stoichiometry.
First, let us set `8UO6-assembly1.cif` as a target and `8UO6-assembly2.cif` as model:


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

We can do all-vs-all bidirectional comparison by just providing multiple models and setting no target:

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

We can enable atom-atom contact area comparison alongside the default residue-residue contact area comparison, and also add reporting of identity percentages between the atoms/residue/chains in inputs structures:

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

We can also limit the assessment scope by providing a contract selection specified using the [CAD-score-LT filtering (selection) system](https://www.voronota.com/expansion_lt_cadscore/#filtering-selection-system).
For example,lest us asses only contacts between base-pairs:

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

We can use additional options to:

* save sequence alignments used to renumber the residues in structures before comparison;

* request creation of an output directory with details: list of all input files, chain renaming log, saved sequence alignments, global scores table, etc.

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

Local scoring is requested by specifying a list of local scoring output formats (can include 'table', 'pdb', 'mmcif', 'contactmap', 'graphics-pymol', 'graphics-chimera')
and a list of local scoring output levels (can include 'atom', 'residue', 'chain').

Let us first generate some basic local scoring representations on residue level:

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

From the global scoring output we know the assigned target ids (`t_id`) and model ids (`m_id`) that are used in formin filenames of local scoring files:

```
target              model               t_id  m_id  residue_residue_cadscore  atom_atom_cadscore  renaming_of_model_chains  identity_of_residues  identity_of_atoms  identity_of_chains
8UO6-assembly1.cif  8UO6-assembly2.cif  0     1     0.886765                  0.670863            .                         100                   100                100
8UO6-assembly2.cif  8UO6-assembly1.cif  1     0     0.873989                  0.662268            .                         100                   100                100
```

Then we can view the open/view the local scoring files for every done target-model comparison.

Let us view the per-contact scores:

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

The contacts with `cadscore` value of `-1` are those that are present in the model, but not present in the target, and therefore not assessed.

Now let us view the local scores summarized per-residue:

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

The residue with `cadscore` value of `-1` are those that are have contact areas in the model, but not in the target, and therefore not assessed.

Now let us view the target structure colored by the local scores summarized per-residue. Let us open in in PyMol:

```bash
pymol "./output_with_local_scores_basic/local_scores/t0m1/t0m1_cadscores_residue_residue_summarized_per_residue_on_target.pdb"
```

In PyMol, let us color it by b-factors that were assigned to be per-residue CAD-score values:

```
spectrum b, red_white_blue, minimum=0, maximum=1
```

and get something like

![target structure colored by the local scores summarized per-residue](img_rr_on_target.png)

Now let us view the model structure colored by the local scores summarized per-residue. Let us open in in PyMol:

```bash
pymol "./output_with_local_scores_basic/local_scores/t0m1/t0m1_cadscores_residue_residue_summarized_per_residue_on_model.pdb"
```

In PyMol, let us color it by b-factors. As it is a model structure, some residues may not have been assesed - they are assigned occupancy of 0, let us color them in gray:

```
spectrum b, red_white_blue, minimum=0, maximum=1
color gray, (q=0)
```

and get something like

![model structure colored by the local scores summarized per-residue](img_rr_on_model.png)


# Focused scoring

From the basic residue-level local scoring results we can identify residue where it may be interesting to focus both global and local scoring.

For example, let us focus on contacts involving the side-chains of residues from 78 to 84, and calculate atom-level local scores and visualizations:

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

Let us look at a target structure

```bash
pymol output_with_local_scores_focused/local_scores/t0m1/t0m1_cadscores_atom_atom_summarized_per_atom_on_target.pdb
```

and color and show scored astoms in PyMol:

```
spectrum b, red_white_blue, minimum=0, maximum=1
color gray, (q=0)
hide cartoon
show ribbon
show sticks, byres (q>0)
```

and get something like

![focused atom-level coloring of target structure](img_focused_atom_scores.png)

Let us alsovisualize the relevant contacts and their per-contacts scores by running the relevant generated script

```bash
pymol \
  output_with_local_scores_focused/local_scores/t0m1/t0m1_cadscores_atom_atom_summarized_per_atom_on_target.pdb \
  output_with_local_scores_focused/local_scores/t0m1/t0m1_cadscores_atom_atom_on_target.py
```

and adjusting the atom display slightly:

```
color gray, (q=0)
color green, (q>0)
hide cartoon
show ribbon
show sticks, byres (q>0)
```

![focused colored atom-atom contacts on target structure](img_focused_contact_scores.png)

Finally, let us view the scores per atom-atom contacts:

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
