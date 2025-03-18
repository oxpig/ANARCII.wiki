The ANARCII package is a suite of transformer language models that take antigen receptor sequences such as antibodies or TCRs and predict the IMGT (or alternate scheme) numbering through auto-regressive inference.


# Under the hood
The suite contains 5 models: 
* Antibody accuracy - predicts chain H, K or L and numbering, speed = ~29,000 sequences per minute on an A100.
* Antibody speed - predicts chain H, K or L and numbering, speed = ~47,000 sequences per minute on an A100.

* TCR accuracy - antibody accuracy model with expanded weights (vocabulary expansion) and fine tuned on TCR sequences to predict chain A, B, G or D and numbering (does not predict H, K or L).
* TCR speed - antibody speed model with expanded weights (vocabulary expansion) and fine tuned on TCR sequences to predict chain A, B, G or D and numbering (does not predict H, K or L).

* Shark/VNAR (accuracy model only) - antibody accuracy model fine tuned on a small dataset of shark VNAR sequences from PLAbDab-Nano (https://opig.stats.ox.ac.uk/webapps/plabdab-nano/) which were numbered using antibody accuracy model with conditioning to correct outputs to conform fully to IMGT definitions.


## Differences between models

The accuracy models show slightly improved agreement with the original ANARCI numbering predictions on held out test sets. They also are more consistently able to identify conserved residues in rare sequence types not seen in training. For this reason we recommend using the accuracy models when compute/time is not limited or else when working with rare or novel sequence types and formats not well represented in antibody databases such as OAS  which formed the training data for these models (https://opig.stats.ox.ac.uk/webapps/oas).

