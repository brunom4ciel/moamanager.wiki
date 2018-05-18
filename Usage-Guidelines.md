# Features

* [Register](#register)
* [Password Reset](#reset)
* [Log in](#login)
* [System Monitor](#monitor)
* [File Manager](#file)
* [Script Manager](#script_manager)
* [Script Creator](#creator)
* [Task Initializer](#initializer)
* [Task Report](#report)
* [Task Manager](#task_manager)
* [Data Extraction](#extract)
* [Statistical](#statistical)
* [Trash](#trash)
* [Backup](#backup)

## Register<a name="register"></a>, Password Reset<a name="reset"></a>, and Log in<a name="login"></a>
![Register](https://image.ibb.co/kRkxaS/register.png)
![Password Reset](https://image.ibb.co/eNiHaS/password_reset.png)
![login](https://image.ibb.co/cOBdFS/login.png)

Each user has his/her account with customized directories for scripts, files, backups, and trash bin, independent from those of other users. For this, it is necessary to register in the MOAManager, creating a user and a password. In case of loss/forgetting of the password, it is possible to recover it informing the registered e-mail.

***
## System Monitor<a name="monitor"></a>
![System Monitor](https://image.ibb.co/gsgH9n/monitor.png)

Taking into account the possibility of more than one user sharing resources from the same machine, it is possible to see its availability in a visual way. Thus, MOAManager provides information related to memory, CPU, and hard drive usage to help the user in choosing the most appropriate set up of resources for the experiments, e.g. the number of threads.

***
## File Manager<a name="file"></a>
![File Manager](https://image.ibb.co/n0WvvS/file_manager.png)

On the File Manager page, it is possible to view scripts, compress ZIP files, documents, and more. The features available in this environment are:

* Integrated Script Reader
* Integrated Script Creator
* Supports documents
* Integrated Script Running
* Copy, move and zip multiple files
* Transfer files from your PC/Mac using an upload
* Create and extract ZIP files
* Delete and restore files
* Support backup files
* Statistical tests:  Friedman

***

## Script Creator<a name="creator"></a>
![Script Creator](https://image.ibb.co/b7tKN7/script_creator.png)

Experiments can be configured to be run on MOA. For this, the user must select the evaluation methodology, the base classifier(s), the change detection method(s), and the dataset(s). In the latter, if the user chooses to use an artificial dataset, it is possible to specify the specific dataset generator(s), the size (in instances), the number of drifts, and the width of the drifts. If the user chooses a real-world dataset, the file location must be specified to be included in the command.

In addition to the generation of MOA commands, MOAManager offers the option to repeat them **n** times, varying the seeds of the datasets, automatically calculating the confidence intervals of accuracy, memory usage, and run-time of each script. It is important to note that this option is only available for artificial datasets.

***

## Script Manager<a name="script_manager"></a>
![Script Manager](https://image.ibb.co/mxFc9n/script_manager.png)

MOAManager also allows the user to manage scripts created through an interface. Thus, various actions can be performed, including creating/deleting files and directories, compressing/decompressing files, and executing one or more scripts.

***

## Task Initializer<a name="initializer"></a>
![Task Initializer](https://image.ibb.co/iLqAUn/task_initializer.png)

Different MOA commands can be inserted sequentially into a **text area** to be run in the order they appear. The tool also allows that an execution script is loaded or saved for future use and the outputs of the experiments are stored in folders previously defined by the user (option **Save results in folder**).

Besides, in order to optimize the run-time, MOAManager allows that the experiments are executed using **n** processes (cores), where **n** is a user-defined value (option **Number of Process Parallel**). It is also possible to set the maximum amount of memory used per process, allowing better control over machine resources (option **Memory Used by Process**).

Finally, before starting an execution script, MOAManager allows the user to specify an email address and/or a mobile phone number. In this case, when the execution of the script is finished, the user is informed by email and/or SMS message (option **Notification**).

***
## Task Report<a name="report"></a>
![Task Report](https://image.ibb.co/kgneN7/task_report.png)

It provides information related to running scripts (e.g., start time and end time), and also stores in a log file information on failures that may have occurred.

***
## Task Manager<a name="task_manager"></a>
![Task Manager](https://image.ibb.co/gb4th7/task_manager.png)

In addition to the "System Monitor" functionality, its possible see, through an interface, the active processes on the machine. The idea is to enable a more detailed view of what is being done.

***
## Data Extraction<a name="extract"></a>
![Data Extract](https://image.ibb.co/cwC2gn/Selection_002.png)

Once the experiments have been processed, it is possible to extract various information from the output files in **Data Extraction**. In this way, the available options are:

* Accuracy: corresponds to the average hit of the method being evaluated. This average is estimated from the selected evaluation metric (TestThenTrain or Prequential). It is important to note that since the amount of repetitions has been defined to be greater than or equal to 1 (see **Script Creator**), the output of accuracy will be the final average of the repetitions (average of averages).

* Timer: corresponds to the runtime (in seconds) required to process the method being evaluated. 
Memory: The amount of memory used in bytes per second (Bytes / s). If the number of repetitions is greater than or equal to 1, the timer output will be the average of the times for each repetition.

* Memory: corresponds to the amount of memory used in bytes per second (Bytes/sec). If the number of repetitions is greater than or equal to 1, the memory output will be the average of the values of each repetition.

* TP+FN+Others: returns, in a same line, the distance between the exact point of the drift and the detection of the method (in instances); the number of false negatives (FN), false positives (FP), true negatives (TN), and true positives (TP); precision; recall; MCC; and F1. If the number of repetitions defined is greater than or equal to 1, the drift distance will be the average of the distances. The FN, FP, TN, and TP will be the sum of the detections of each repetition, with the other metrics (precision, recall, etc.) calculated from these sums.

* Dist, FN, FP, TN, TP, Precision, Recall, MCC, and F1: returns, individually, each of the features presented in the previous item. These individual options have been added to allow greater flexibility for the user in the data output.

* Confidence Interval: in the case where the number of repetitions of Accuracy, Timer and Memory is greater than or equal to 1, by checking this option, the final averages of these results will be accompanied by their respective intervals, with 95% confidence.

* Breaking Line(s): 

* Decimal Separator: from this functionality, it is possible to define which decimal separator to use in the data (e.g., point[.] or comma[,]).

* Result Data: defines the format in which data output will be displayed in the browser (HTML, TXT, or LaTeX).

* Export File: defines the format for outputs to be saved in a file. The last two options (Save in file and Overwrite existing file), if selected, save the file to the location where the MOAManager is running (e.g., on a remote server).

* Statistical Test: defines whether to perform the Shaffer statistical test automatically.


***
## Statistical Tests<a name="statistical"></a>
![Statistical Tests](https://image.ibb.co/cFaxaS/statistical_tests.png)

The functionality related to the calculation of the statistical tests will be available in the link **Statistical**, located in the main menu. To perform the test, the results of the experiments should be inserted in the related **text area**. Each column should contain the different results of the same method, while the rows should be related to the different datasets.

After completing the **text area**, the next step is to select which post-test will be used if statistical differences are found in the Friedman test. The options available are Shaffer, Nemenyi, Holm, Bonferroni-Dunn, and Bergmann-Hommel. It is important to note that the Bergmann-Hommel post-test, because it has an exponential computational complexity, is not recommended when the number of methods to be compared is greater than eight. Finally, all tests are performed with 95% confidence.

***
## Trash<a name="trash"></a>
![Trash](https://image.ibb.co/f5EFvS/trash.png)

* Move a file to the trash - To remove a file from your Drive, put it in your trash. The file will stay there until you empty your trash. When you put a file in the trash.
* Empty your trash - You can permanently delete an individual file or empty your entire trash.
* Recover a file from the trash - If there’s a file in your trash you want to keep, put it back in "My Workspace.".

***
## Backup<a name="backup"></a>
![Backup](https://image.ibb.co/cGFNaS/backup.png)

A Backup manager with a simple user interface and with all the essential functionalities for a home or regular office user. It contains two modes, first for folders and the second one for files.

***


