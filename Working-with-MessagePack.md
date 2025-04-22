MessagePack is an excellent way of working with big data (see https://msgpack.org/). It allows for memory efficient serialisation of large files, this means you can read and write without blowing up RAM usage.

**In our tests, we find that the model uses ~7-10 GB of RAM (peak usage during inference) for every 100,000 sequences being processed.**

<br>

### Writing to MessagePack

ANARCII decides to write to a msgpack output based on the number of sequences being processed, and whether that number exceeds the **`max_seqs_len`** *(int, default=102400)* value. **`max_seqs_len`** is set on model instantiation.

```python
# Lets enter batch mode and create a msgpack file by setting max_seqs_len to 2.
model = Anarcii(
    seq_type="antibody",
    mode="accuracy",
    max_seqs_len=2,
)

```


You can reduce **`max_seqs_len`** to ensure the model does not run out of RAM when processing and just write to a **`.msgpack`** file, or else increase **`max_seqs_len`** when working with lots of RAM (1M sequences will use ~100G of RAM) so that outputs are returned as a Python dictionary object held in memory which can be processed downstream.

```python
seq = "./example_data/monoclonals_clean.fasta"

# Results is the path to the msgpack file.
results = model.number(seq)

```

The model will print the path to the serialised msgpack file.

```console
 Serialising output to anarcii-7a357575-3f3b-45d7-82c9-abe13ceb4c98-imgt.msgpack as the number of sequences exceeds the serialisation limit of 2.
```

The returned object is also the path.
```python
print(results)
```

Returns
```console
anarcii-7a357575-3f3b-45d7-82c9-abe13ceb4c98-imgt.msgpack
```

Regardless of being in batch mode or not, any ANARCII output can be written to a MessagePack with the path of choice.

```python
model.to_msgpack("my_file_path.msgpack")
```

```console
Last output saved to my_file_path.msgpack in scheme: None.
```

<br>

### Reading a MessagePack file


<br>

### Converting to a csv