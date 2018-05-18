## Welcome to the moamanager wiki!
Beginners are strongly recommended to read the following:

1. The concepts page, which provides a very light overview of how the MOAManager works [clique here](https://github.com/brunom4ciel/moamanager/wiki/Usage-Guidelines).
2. The getting started page, which gives an introduction to installing and configuring the MOAManager [clique here](https://github.com/brunom4ciel/moamanager/wiki/Installing).
3. A short introduction to MOA concepts, and to MOAManager itself, is also available in the [technical guide](https://github.com/brunom4ciel/moamanager/wiki/technical-guide).

This site aims to be a comprehensive guide to MOAManager. We cover topics such as getting and your MOAManager up and running, creating and managing your Scripts, customizing the tool. Also, we give you some advice on how to participate in the future development of MOAManager.

## Tool features

**Creating execution scripts:** different MOA commands can be inserted sequentially into a _text box_ to be run in the order they appear. The tool also allows that an execution script is loaded or saved for future use and the outputs of the experiments are stored in folders previously defined by the user.

**Repetitions to calculate confidence intervals:** in addition to the generation of MOA commands (previous item), MOAManager offers the option to repeat them _n_ times, varying the seeds of the datasets, automatically calculating the confidence intervals of accuracy, memory usage, and run-time of each script. 
It is important to note that this option is only available for artificial datasets.

**Definition of processes**: in order to optimize the run-time, MOAManager allows that the experiments are executed using _n_ processes (cores), where _n_ is a user-defined value. 
It is also possible to set the maximum amount of memory used per process, allowing better control over machine resources.

**Notification**: before starting an execution script, MOAManager allows the user to specify an email address and/or a mobile phone number. In this case, when the execution of the script is finished, the user is informed by email and/or SMS.

**Availability of machine**: often experiments are run on shared servers. For this reason, the tool also provides information related to memory, CPU, and hard drive usage to help the user in choosing the most appropriate set up of resources for the experiments, e.g. the number of threads.

**User accounts**: Each user has his/her own account with customized directories for scripts, files, backups, and trash bin, independent from those of other users.

**Multiple MOA versions**: MOAManager does not restrict its use to a particular version of MOA. 
It is possible for each user to have one or more versions associated with his/her account, including their own modifications if necessary.


**Pausing the experiments**: at any time, the user can choose to pause the experiments. This interruption includes closing all involved cores. In addition, the tool also allows killing specific threads.

**Resumption of the experiments**: in case of interruptions, voluntary or not. It is possible to resume the execution from the point where it was stopped. Usually, the larger the experiment size (number of scripts), the longer the processing time, increasing the likelihood of using this feature, avoiding the need to re-execute scripts that had already finished.


**Extraction of results**: after the execution of a set of scripts is finished, the MOA framework will have created some output files, one for each script. The MOAManager tool can easily extract specific information from all these output files at once, e.g., average accuracy, run-time, etc. and place them on a single location (table).

**Calculation of metrics for change detectors**: from the extraction performed on the output files, the MOAManager tool also calculates several metrics such as the confusion matrix components, false positives (FP), false negatives (FN), true positives (TP), and true negatives (TN), precision, recall, F-Measure (F1 score), Matthews correlation coefficient (MCC), and the mean distance between the real drift positions and the detected positions (only on synthetic datasets).

**Statistical calculations**: another available feature is the statistical calculations for accuracy, run-time, and memory usage. 
If the repetition facility has been used, the user can include their respective intervals, with _p_% of confidence. 
Also, if there is a need to perform comparisons between different results (e.g., the accuracy of several methods), the user may choose to use the Wilcoxon signed ranks or the Friedman test. 
In the latter, the tool also calculates the post-hoc tests using the methods of Bonferroni-Dunn, Nemenyi, Holm, Shaffer, and Bergmann-Hommel.

**Formatting of results**:
once the desired results are extracted, the user can choose to save them in the following formats: LaTeX, CSV, HTML or TXT. 

## Bug reports
If you find an issue with the tool, please report it so that it can be fixed in a future release. Problems can be reported by email <bifm@cin.ufpe.br>.