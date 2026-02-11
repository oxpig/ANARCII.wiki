If using ANARCII for a screening tool, then we recommend raising the internal score cutoffs which as set to ensure rare sequence formats such as VNARs always numbered despite being highly dissimilar from conventional antibody sequences.

The best way to do this is to use the new flag when instantiating the model.

```python

model = Anarcii(seq_type="antibody", low_score_warn=True)

```

However this will print a warning to allow the users to manually inspect those sequences in the results dict. If a user is highly confident that their sequences of interest are above a certain threshold, then they can manually change the score in the codebase.

https://github.com/oxpig/ANARCII/blob/main/src/anarcii/inference/model_runner.py

```python
# A cutoff score to consider a sequence as well numbered by the language model.
CUTOFF_SCORE = 15

# For TCRs and VNARs this needs to be higher.
TCR_CUTOFF_SCORE = 25

VNAR_CUTOFF_SCORE = 24
```

Manually altering this in the codebase and rerunning pip install on the local folder will change these.