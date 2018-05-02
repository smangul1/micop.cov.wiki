# Ground true

https://www.dropbox.com/sh/3ix5dvryr3us3t5/AABYHRvwUhBxjB8bP0t8V0oba/filtered?dl=0


# Results of the methods

- First, we need to find the name of the method by looking in this file : description.properties and extract anonymous_name=mad_davinci_5

https://github.com/dkoslicki/CAMIProfilingAnalysis/tree/master/data/submissions_evaluation


For example, 
https://github.com/dkoslicki/CAMIProfilingAnalysis/blob/master/data/submissions_evaluation/569d1d88fa36f66908e66cd0/description.properties

- Search this directory using the anonymous_name

https://github.com/dkoslicki/CAMIProfilingAnalysis/tree/master/data/profile_submissions

# Detect TP and FP

-  Remove the header line
- Run this 

```
awk 'NR==FNR{c[$1]++;next};c[$1] == 0' CAMI_low_S001 CLARK_low_S001 > FP_CLARK_low_S001
awk 'NR==FNR{c[$1]++;next};c[$1] > 0' CAMI_low_S001 CLARK_low_S001 > TP_CLARK_low_S001
```

- Extract species, if not a possible genus by using grep for example 


# Paper data is taken from 
https://www.nature.com/articles/nmeth.4458


# 

/u/home/j/jrotman/project-zarlab/cami/cami_submissions/high_S001


CLARK_TP_sorted
CLARK_FP_sorted
