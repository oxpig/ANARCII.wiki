The ANARCII package is a suite of transformer language models that take antigen receptor sequences such as antibodies or TCRs and predict the IMGT (or alternate scheme) numbering through auto-regressive inference.


## Quick start
Select the type of sequence (antibody, tcr, shark or unknown) and instantiate the model. Call the number method on a list of sequences, path to a fasta or PDB file.
```python
from anarcii import Anarcii

model = Anarcii(seq_type="antibody")

seqs = ["DVVMTQTPLSLPVSLGDQASISCRSSQSLVHSNGNTYLNWYLQKAGQSPKLLIYKVSNRFSGVPDRFSGSGSGTDFTLKISRVEAEDLGIYFCSQTTHVPPTFGGGTKLEIKR",
        "LPGARCAYDMTQTPASVEVAVGGTVTIKCQASQSISTYLSWYQQKPGQRPKLLIYRASTLASGVSSRFKGSGSGTEFTLTISGVECADAATYYCQQGWSSSNVENVFGGGTEVVVKG"]

results = model.number(seqs)
```

The results object is a list equal to the number of sequences. Each element is a tuple, the first element being the numbering.
```python
results[0][0]
```

```shell
[((1, ' '), 'D'),
 ((2, ' '), 'V'),
 ((3, ' '), 'V'),
 ((4, ' '), 'M'),
 ((5, ' '), 'T'),
 ...
```

The second element is a dictionary of the meta data.
```python
results[0][1]
```
```console
  {'chain_type': 'K',
   'score': 30.665,
   'query_start': 0,
   'query_end': 111,
   'error': None,
   'scheme': 'imgt',
   'query_name': 'seq0'}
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

