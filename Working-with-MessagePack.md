MessagePack is an excellent way of working with big data (see https://msgpack.org/). It allows for memory efficient serialisation of large files, this means you can read and write without blowing up RAM usage.

ANARCII decides to write to a msgpack output based on the number of sequences being processed, and whether that number exceeds the **`max_seqs_len`** *(int, default=102400)* value. **`max_seqs_len`** is set on model instantiation.

```python
# Lets simulate entering batch mode and creating a msgpack file by setting max_seqs_len to 2.
model = Anarcii(
    seq_type="antibody",
    mode="accuracy",
    max_seqs_len=2,
    ncpu=1
)

```


You can reduce this to ensure that the model does not run out of RAM when processing and just write to a **`.msgpack`** file, or else increase it when working with lots of RAM (1M sequences will use ~100G of RAM) so that outputs are returned as a Python dictionary object held in memory which can be processed downstream.