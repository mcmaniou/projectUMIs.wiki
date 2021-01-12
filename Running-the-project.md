The framework consists of three scripts:
- UMIsProject.R 
- casesWorkflows.R
- functions.R

In order to run the project, use the following command:
```
source("UMIsproject.R")
```

By default the project runs using the sample input provided in the Datasets folder and its appropriate parameters. If you want to run your own data, change the input parameters in the UMIsProject.R script.
 
The input data must be provided in fastq files and it is assumed that the UMI is placed at the beginning of each sequence e.g.
```
@M03403:12:000000000-CNPJD:1:1101:17452:1456 1:N:0:CCCTCATC+CTGTCGCT
GTAAAACGACGGCCAGTCTCTCACTTCAATCCTTACCATCAAGTCCGTAGAGAAAGAAGACATGGCCGTTTACTACTGTGCTGCGTGGGACGGAGAAACTCTTTGGCAGTGGAACAACACTCCCTATAGTGAGTCGTATTAAGATCGGAAGAGCACACGTCTGAACTCCAGTCACCCCTCATCATCTCGTATGCCGTCTTCTGCTTGAAAAAAAAAAATGAGTTCTGTAAAAATGAATATTAGTGACGTTT
+
AB33ADFBBDBBGAEGGGGFGGHHHHF55FEEGHHHHGHHB3AGHGGEGGFHGAGHHHGFGHHHGAFEEFCGHHHHHHGHHEHF?EGGGHHGGE?/0FFGHHHHHEHGGHHHHHHHHHGGHHHHHHHFGHFBFHHCGHHHBDGHHBFD?FGHHHFFHHGHEHFBGHHHGHHDDHGDHGEDCGF0C0:GF::CF00;.9F.FG0FFFF.0;FF@-;=9-9//:9//:/:/9///.9////////////.../
```

The output data are stored also in fastq files, named the same as the input files with an added ```_corrected``` suffix and the name of the folder can be provided by the user. The files contain the corrected sequences (without the UMI) and their quality. It is worth mentioning that the new sequence ID is constructed by combining the ID of one of the input sequences, that has that same UMI, and the UMI itself e.g.
```
@M03403:12:000000000-CNPJD:1:1101:17452:1456 1:N:0:CCCTCATC+CTGTCGCT GTAAAACGACGG
CCAGTCAGTCTAAACCCTCCCTCCCGTGATACCCGTCGATGAACAGGGATTGGGCGAGGGGCACTAGCCTGTGTGAGACGTAATTGTTTTATGGTGGAACATCATGACTCCTAGTGCTTAGTAGTAGTAAGGGCGGAAGAGCACCCGGCACTCCAGCAAACACTCCTCATCCCCTCTGTAGTCAGCTTCTTGAAGAAAAAAAAAGAACACTAATCACCACTCATCACCCCTCATCTCGT
+
FFFGGGFFFFGGFGGGGGGFGGGFGFGFFFFFGGGGGFFEFFFGGGGFGEFEEEFEFFEEEGFFGFGFFGFGFFEEFFGEGEGGGEGGGEFGGFFFFFGFGGGGFFFFGFFGFFFFFFFEFFFEFFFFFFFFEFEEEEEFEEFEEFEEFEFFFFFFEEEEFEFEFEFFFFEEECEEEDDDDEDDDEEDDEEDDDDCDDDCC@;?C<;@:A=9;?@=?A;@>@=>A=@?A??A@?@;@@;
```

### Inputs
The main script has the following inputs:
- ```pairedData```: boolean variable that indicates, whether data are paired ```T``` or single ```F```. 
- ```UMIlocation```: variable that indicates, whether UMI is located only in Read1 ```R1``` or Read1 and Read2 ```R1 & R2```.
- ```UMIlength```: the length of the UMI sequence.
- ```sequenceLength```: the length of the read sequence. 
- ```countsCutoff```: min read counts per UMI, for initial data cleaning.
- ```UMIdistance```: max UMI distance for UMI merging.
- ```sequenceDistance```: max sequence distance for UMI merging.
- ```filepath1```: filepath of the Read1 input file. 
- ```filepath2```: filepath of the Read2 input file.
- ```outputsFolder```: name or filepath of the outputs folder.