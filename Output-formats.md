After instantiating and running the model on some sequences, the standard output is a list of tuples [(numbering, meta_dict),...].

```python
from anarcii import Anarcii

model = Anarcii(seq_type="antibody")

seqs = ["DVVMTQTPLSLPVSLGDQASISCRSSQSLVHSNGNTYLNWYLQKAGQSPKLLIYKVSNRFSGVPDRFSGSGSGTDFTLKISRVEAEDLGIYFCSQTTHVPPTFGGGTKLEIKR",
        "LPGARCAYDMTQTPASVEVAVGGTVTIKCQASQSISTYLSWYQQKPGQRPKLLIYRASTLASGVSSRFKGSGSGTEFTLTISGVECADAATYYCQQGWSSSNVENVFGGGTEVVVKG"]

results = model.number(seqs)
```

<br>

## Python objects

### Lists

### Dictionary

### Legacy format


<br>


## Alternate number schemes

<br>

## Files

### Text

### JSON

### CSV


# Issues with output files in unknown mode

