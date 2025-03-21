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

**`--seq_type`**, **`-t`** - Sequence type (default: antibody). One of antibody, tcr, shark or unknown.

**`--batch_size`**, **`-b`** - Batch size for processing (default: 32).

**`--cpu`**, **`-c`** - Run on CPU (default: False, if available runs on a GPU).

**`--ncpu`**, **`-n`** - Number of CPU threads to use (default: -1, all available).

**`--mode`**, **`-m`** - Mode for running the model (default: accuracy).

**`--output`**, **`-o`** - Specify the output file (must end in .txt, .csv or .json).

**`--verbose`**, **`-v`** - Run on CPU (default: False).
