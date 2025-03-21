### Using the command line interface

Basic command line usage involves passing a single sequence.
```shell
anarcii DVVMTQTPLSLPVSLGDQASISCRSSQSLVHSNGNTYLNWYLQKAGQSPKLLIYKVSNRFSGVPDRFSGSGSGTDFTLKISRVEAEDLGIYFCSQTTHVPPTFGGGTKLEIKR
```

However all flags can be accessed.
```shell
anarcii --seq_type antibody --ncpu 4 --mode speed --output myseq.txt DVVMTQTPLSLPVSLGDQASISCRSSQSLVHSNGNTYLNWYLQKAGQSPKLLIYKVSNRFSGVPDRFSGSGSGTDFTLKISRVEAEDLGIYFCSQTTHVPPTFGGGTKLEIKR
```

The path to a fasta file can be provided as well as **`max_seqs_len`** argument to expand.

```shell
anarcii --seq_type antibody --ncpu 4 --mode speed --output myseq.txt --max_seqs_len 2000000 seqs.fasta
```

<br>

### All CLI flags

**`--seq_type`**, **`-t`**

**`--batch_size`**, **`-b`**

**`--cpu`**, **`-c`**

**`--ncpu`**, **`-n`**

**`--mode`**, **`-m`**

**`--output`**, **`-o`**

**`--verbose`**, **`-v`**
