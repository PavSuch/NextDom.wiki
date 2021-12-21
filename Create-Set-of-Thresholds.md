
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
