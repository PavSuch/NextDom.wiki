NextDOM Set of Thresholds Creator program is a part of NextDOM 2.0 software and calculates individual thresholds for each nucleotide position based on the sequencing data of healthy donors. Sequencing data of healthy donors can be prepared in an excel file or as text files with defined structure. The output of the program is also either an excel file or multiple CSV files with thresholds. The individual files contain LoB (limits of blank), LoD (limits of detection), LoQ (limits of quantification) values. The graph that are displayed after calculating the thresholds show the difference between the limits for each position and the limits overall for both types od substitutions (transversion, transition).


## Calculating Algorithm

The DNA sequence region containing more than 1000 reads is necessary to calculate the thresholds. Poor read quality often occurs at the beginning and end of sequencing and must be eliminated. The reads of each nucleotide position are normalized to 3000 reads and the individual thresholds are calculated at the significance level (p-value=0.05).

The Set of Thresholds for each position depends on the chemistry used, the sequencer and the individual errors. Therefore, it is necessary to create an individual set of thresholds based on the sequencing of healthy donors on the basis of which the natural background is defined. Using the sequences of healthy donors you can determine LoB, LoD and LoQ. 

The limits were estimated using two approaches. The first approach hypothesizes that the change of each specific nucleotide happens regardless of its position in the amplicon. The second approach hypothesizes that some positions in the sequenced region are more error prone than others. To set the LoQ calculation, the group of samples with known levels of BCR::ABL1 mutations and samples with un-mutated BCR::ABL1 were analysed. LoQs were set as a fivefold the LoDs.


## Create Set of Thresholds
![Homepage Set of Thresholds](https://github.com/PavSuch/NextDomSource/blob/main/TutorialPicture/Tutorial2.png)

* **Load Healthy Donors Files**: Choose a folder with csv files or one xlsx file, where each  healthy donor will have one sheet. Format of healthy donor files must be [Part1 pattern](https://github.com/PavSuch/NextDom/blob/main/Example/Pattern/Sample_PART1_Report1.txt).

* **Save as**: 
     * **xlsx** one file with results of statistics and csv file with Set of thresholds
     * **csv** five files with results of statistics including file with Set of thresholds.

* **Number of Normals**: Count of healthy donors to analyse. If set 0, will be use count of file in folder or sheets in xlsx file.

* **Distribution charts**: LoB or LoD distribution chart with two graph (transition or transversion confusion)

## Run Set of Thresholds Application
