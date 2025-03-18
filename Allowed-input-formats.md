**Please note:**  If you pass the model a list of sequences, or fasta file which contains **more than 102,400 sequences** - then the outputs will be written to a temp file from which you can obtain a csv/json/text output. 

**The model will not return an object in python.** This is to prevent excessive usage of RAM. If you have a lot of RAM, then the **max_seqs_len** variable can be modified to ensure the model holds the numbered sequences in memory and these are held in the results variable.

<br>

# Python lists

If running in Python then the model can process either a list of sequences, or else a list of tuples of the format (name, SEQUENCE). The output will be the same, except when passed a list without names the model will name every sequence as seq0, seq1 etc.


```python
from anarcii import Anarcii

model = Anarcii(seq_type="antibody", mode="accuracy")

seqs = ["DVVMTQTPLSLPVSLGDQASISCRSSQSLVHSNGNTYLNWYLQKAGQSPKLLIYKVSNRFSGVPDRFSGSGSGTDFTLKISRVEAEDLGIYFCSQTTHVPPTFGGGTKLEIKR",
        "LPGARCAYDMTQTPASVEVAVGGTVTIKCQASQSISTYLSWYQQKPGQRPKLLIYRASTLASGVSSRFKGSGSGTEFTLTISGVECADAATYYCQQGWSSSNVENVFGGGTEVVVKG"]

results = model.number(seqs)

# Or...

seqs = [("seq0", "DVVMTQTPLSLPVSLGDQASISCRSSQSLVHSNGNTYLNWYLQKAGQSPKLLIYKVSNRFSGVPDRFSGSGSGTDFTLKISRVEAEDLGIYFCSQTTHVPPTFGGGTKLEIKR"),
        ("seq1", "LPGARCAYDMTQTPASVEVAVGGTVTIKCQASQSISTYLSWYQQKPGQRPKLLIYRASTLASGVSSRFKGSGSGTEFTLTISGVECADAATYYCQQGWSSSNVENVFGGGTEVVVKG")]

results = model.number(seqs)
```

<br>

# Fasta files

You can also pass the model the path to a fasta file ending in (**.fa, .fasta, .fa.gz** or **fasta.gz**)

```python
from anarcii import Anarcii

model = Anarcii(seq_type="antibody", mode="accuracy")

seqs = "example_data/monoclonals_clean.fasta"

results = model.number(seqs)
```

<br>

# Running on more than 102,400 sequences

In default mode, ANARCII will process more than 102,400 sequences in batches of 102,400 and write each chunk to a temporary file. This file can then be converted to a csv/json/text file by calling the to_..() methods from the model.

### Writing outputs to csv/json/text

```python
from anarcii import Anarcii

model = Anarcii(seq_type="antibody", mode="accuracy")
seqs = "example_data/one_million_seqs.fasta"

# results is empty
results = model.number(seqs)
print("Length of output list:", len(results), "\n")

# sequences can be written to a csv/json/text file
model.to_csv("my_seqs.csv")
model.to_json("my_seqs.json")
model.to_text("my_seqs.txt")
```

```console
Length of output list: 0

Last output saved to ./example_outputs/tmp.csv
Last output saved to ./example_outputs/tmp.json
Last output saved to ./example_outputs/tmp.txt
```

<br>


### Increasing the max_seqs_len threshold and storing more in RAM

If you are not limited by RAM and want to number your millions of sequences then immediately proceed to some other task in python (or write to a pickle file), then you can increase the *max_seqs_len* to ensure that ANARCII will hold all numbered outputs in RAM and return a complete object.

```python
from anarcii import Anarcii

model = Anarcii(seq_type="antibody", mode="accuracy", max_seqs_len = 1_000_001)
seqs = "example_data/one_million_seqs.fasta"

# results is empty
results = model.number(seqs)
print("Length of output list:", len(results), "\n")
```

```console
Length of output list: 1000000

```

<br>

# PDB/mmCIF files