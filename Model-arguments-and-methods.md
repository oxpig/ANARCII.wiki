When the model is instantiated it can be done minimally:

```python
from anarcii import Anarcii

model = Anarcii()

seqs = ["EIVMTQSPDTLSVSPGERATLSCRASESISSNLAWYQQKPGQVPRLLIYGASTRATGVPARFTGSGSGTEFTLTISSLQSEDFAVYYCQQYNNRLPYTFGQGTKLEIKRTVAAP",
        "DIVMTQSRDTLSVSPGERATLSCRSSESISSNLEWYQQKPGQVPRLLIYGISTRATGVPQRFTGSGSGTQFTLTISSLQSQDFQVYYCQQYNNRLPYTFGQGTKLEIKRTVQQP"]

results = model.number(seqs)
```

Or the arguments can be used to modify the model being run, inference speed and output data formats.


#### seq_type
Default = "antibody"
Options = "anitbody", "tcr", "shark", "unknown"

#### mode

#### batch_size

#### cpu

#### ncpu

#### legacy_format

#### verbose

#### debug_input
     
#### max_seqs_len