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

From inspection of sequence score distributions we can observed that they are different for each model, therefore we worked out those scores that fall roughly 3-5SD below the median (did not use mean as the data had a long tail), or esle where the datasets visibly diverged on the plots (see TCRs) and used these as warnings.

```python
    warning_thresholds = {
        "antibody_accuracy": 25,
        "antibody_speed": 22.5,
        "tcr_accuracy": 32.5,
        "tcr_speed": 32.5,
        "shark_accuracy": 24.5,
        "shark_speed": 24.5,
    }
```

See the difference between antibody accuracy and speed models below:

### Accuracy
<img width="4000" height="200" alt="antibody_accuracy_tcrs" src="https://github.com/user-attachments/assets/fccd9851-3615-451a-8af2-b9ebefb75966" />

### Speed
<img width="4000" height="200" alt="antibody_speed_tcrs" src="https://github.com/user-attachments/assets/983da549-b0f7-4891-a74f-5db60e15cfd1" />

## TCRs
### Accuracy
<img width="4000" height="200" alt="tcr_accuracy_tcrs" src="https://github.com/user-attachments/assets/9b8664a6-4b70-4fd8-a1df-4d13ea1269d0" />

### Speed
<img width="4000" height="200" alt="tcr_speed_tcrs" src="https://github.com/user-attachments/assets/52a1e4c5-437d-47b0-9ea1-2f1af3d155e0" />


```