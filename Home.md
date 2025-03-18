The ANARCII package is a suite of transformer language models that take antigen receptor sequences such as antibodies or TCRs and predict the IMGT (or alternate scheme) numbering through auto-regressive inference.

<br>

## Quick start
```python
from anarcii import Anarcii

# Select the type of sequence (antibody, tcr, shark or unknown) and instantiate the model. 
model = Anarcii(seq_type="antibody")

seqs = ["DVVMTQTPLSLPVSLGDQASISCRSSQSLVHSNGNTYLNWYLQKAGQSPKLLIYKVSNRFSGVPDRFSGSGSGTDFTLKISRVEAEDLGIYFCSQTTHVPPTFGGGTKLEIKR",
        "LPGARCAYDMTQTPASVEVAVGGTVTIKCQASQSISTYLSWYQQKPGQRPKLLIYRASTLASGVSSRFKGSGSGTEFTLTISGVECADAATYYCQQGWSSSNVENVFGGGTEVVVKG"]

# Call the number method on a list of sequences, path to a fasta or PDB file.
results = model.number(seqs)

print(results[0][0])
print(results[0][1])
```

<br>

```shell
Using device CUDA with 12 CPUs
[((1, ' '), 'D'), ((2, ' '), 'V'), ((3, ' '), 'V'), ((4, ' '), 'M'), ((5, ' '), 'T'), ((6, ' '), 'Q'), ((7, ' '), 'T'), ((8, ' '), 'P'), ((9, ' '), 'L'), ((10, ' '), 'S'), ((11, ' '), 'L'), ((12, ' '), 'P'), ((13, ' '), 'V'), ((14, ' '), 'S'), ((15, ' '), 'L'), ((16, ' '), 'G'), ((17, ' '), 'D'), ((18, ' '), 'Q'), ((19, ' '), 'A'), ((20, ' '), 'S'), ((21, ' '), 'I'), ((22, ' '), 'S'), ((23, ' '), 'C'), ((24, ' '), 'R'), ((25, ' '), 'S'), ((26, ' '), 'S'), ((27, ' '), 'Q'), ((28, ' '), 'S'), ((29, ' '), 'L'), ((30, ' '), 'V'), ((31, ' '), 'H'), ((32, ' '), 'S'), ((33, ' '), '-'), ((34, ' '), 'N'), ((35, ' '), 'G'), ((36, ' '), 'N'), ((37, ' '), 'T'), ((38, ' '), 'Y'), ((39, ' '), 'L'), ((40, ' '), 'N'), ((41, ' '), 'W'), ((42, ' '), 'Y'), ((43, ' '), 'L'), ((44, ' '), 'Q'), ((45, ' '), 'K'), ((46, ' '), 'A'), ((47, ' '), 'G'), ((48, ' '), 'Q'), ((49, ' '), 'S'), ((50, ' '), 'P'), ((51, ' '), 'K'), ((52, ' '), 'L'), ((53, ' '), 'L'), ((54, ' '), 'I'), ((55, ' '), 'Y'), ((56, ' '), 'K'), ((57, ' '), 'V'), ((58, ' '), '-'), ((59, ' '), '-'), ((60, ' '), '-'), ((61, ' '), '-'), ((62, ' '), '-'), ((63, ' '), '-'), ((64, ' '), '-'), ((65, ' '), 'S'), ((66, ' '), 'N'), ((67, ' '), 'R'), ((68, ' '), 'F'), ((69, ' '), 'S'), ((70, ' '), 'G'), ((71, ' '), 'V'), ((72, ' '), 'P'), ((73, ' '), '-'), ((74, ' '), 'D'), ((75, ' '), 'R'), ((76, ' '), 'F'), ((77, ' '), 'S'), ((78, ' '), 'G'), ((79, ' '), 'S'), ((80, ' '), 'G'), ((81, ' '), '-'), ((82, ' '), '-'), ((83, ' '), 'S'), ((84, ' '), 'G'), ((85, ' '), 'T'), ((86, ' '), 'D'), ((87, ' '), 'F'), ((88, ' '), 'T'), ((89, ' '), 'L'), ((90, ' '), 'K'), ((91, ' '), 'I'), ((92, ' '), 'S'), ((93, ' '), 'R'), ((94, ' '), 'V'), ((95, ' '), 'E'), ((96, ' '), 'A'), ((97, ' '), 'E'), ((98, ' '), 'D'), ((99, ' '), 'L'), ((100, ' '), 'G'), ((101, ' '), 'I'), ((102, ' '), 'Y'), ((103, ' '), 'F'), ((104, ' '), 'C'), ((105, ' '), 'S'), ((106, ' '), 'Q'), ((107, ' '), 'T'), ((108, ' '), 'T'), ((109, ' '), 'H'), ((110, ' '), '-'), ((111, ' '), '-'), ((112, ' '), '-'), ((113, ' '), '-'), ((114, ' '), 'V'), ((115, ' '), 'P'), ((116, ' '), 'P'), ((117, ' '), 'T'), ((118, ' '), 'F'), ((119, ' '), 'G'), ((120, ' '), 'G'), ((121, ' '), 'G'), ((122, ' '), 'T'), ((123, ' '), 'K'), ((124, ' '), 'L'), ((125, ' '), 'E'), ((126, ' '), 'I'), ((127, ' '), 'K'), ((128, ' '), '-')]
{'chain_type': 'K', 'score': 30.665, 'query_start': 0, 'query_end': 111, 'error': None, 'scheme': 'imgt', 'query_name': 'seq0'}
```

<br>

## Under the hood
The suite contains 5 models: 
* _Antibody-accuracy_ - predicts chain H, K or L and numbering, speed = ~29,000 sequences per minute on an A100.
* _Antibody-speed_ - predicts chain H, K or L and numbering, speed = ~47,000 sequences per minute on an A100.

* _TCR-accuracy_ - antibody accuracy model with expanded weights (vocabulary expansion) and fine tuned on TCR sequences to predict chain A, B, G or D and numbering (does not predict H, K or L).
* _TCR-speed_ - antibody speed model with expanded weights (vocabulary expansion) and fine tuned on TCR sequences to predict chain A, B, G or D and numbering (does not predict H, K or L).

* _Shark/VNAR_ (accuracy model only) - antibody accuracy model fine tuned on a small dataset of shark VNAR sequences from PLAbDab-Nano (https://opig.stats.ox.ac.uk/webapps/plabdab-nano/) which were numbered using antibody accuracy model with conditioning to correct outputs to conform fully to IMGT definitions.


<br>


## Differences between models

The accuracy models show slightly improved agreement with the original ANARCI numbering predictions on held out test sets. They also are more consistently able to identify conserved residues in rare sequence types not seen in training. For this reason we recommend using the accuracy models when compute/time is not limited or else when working with rare or novel sequence types and formats not well represented in antibody databases such as OAS  which formed the training data for these models (https://opig.stats.ox.ac.uk/webapps/oas).

The antibody models are capable of identifying conserved residues and CDR regions in TCR sequences - however the chain calls do not correspond, and numbering will be much less accurate than the TCR specific models.

The Shark/VNAR model serves as an example of how conditioning can generate training data which can be used to fine tune the models. This model can successfully identify the large CDR2 gap characteristic of VNAR formats, as well as correctly call the CDR3 regions and identify the starting residues.

