If using ANARCII for a screening tool, then we recommend raising the internal score cutoffs which as set to ensure rare sequence formats such as VNARs always numbered despite being highly dissimilar from conventional antibody sequences.

The best way to do this is to use the new flag when instantiating the model.

```python

model = Anarcii(seq_type="antibody", low_score_warn=True)

```