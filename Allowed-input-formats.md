ANARCII can be used within Python, but also from the command line


# Python lists

If running in Python then the model can process either a list of sequences, or else a list of tuples of the format (name, SEQUENCE). The output will be the same, except when passed a list without names the model will name every sequence as seq0, seq1 etc.

```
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

# Fasta files

You can also pass the model the path to a fasta file ending in (.fa, .fasta, .fa.gz or ,fasta,gz)

```
from anarcii import Anarcii

model = Anarcii(seq_type="antibody", mode="accuracy")

seqs = "example_data/monoclonals_clean.fasta"

results = model.number(seqs)

```

# PDB/mmCIF files