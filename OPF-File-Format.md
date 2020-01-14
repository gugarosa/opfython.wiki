### LibOPF

The original LibOPF file format can be depicted as the following:

```
<# of samples> <# of labels> <# of features>
<0> <label> <feature 1 from sample 0> <feature 2 from sample 0> ...
<1> <label> <feature 1 from sample 1> <feature 2 from sample 1> ...
.
.
.
<n-1> <label> <feature 1 from sample n-1> <feature 2 from sample n-1> ... 
```

Note that the file must be binary with no blank spaces (ASCII representation just for illustration). Also, the first line of the file, 5 3 2, contains, respectively, the dataset size, the number of labels (classes) and the number of features in the feature vectors. The remaining lines contain the sample identifiers, its label and the feature values for each sample.

### OPFython

In OPFython, we almost adopt the same file format as LibOPF. For the sake of easiness, we do not include the header line (# samples, # classes and # features) and we load files from the following extensions: `.txt`, `.csv` and `.json` instead of the binary format.