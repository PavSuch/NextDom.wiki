## How to Prepare Data for NextDOM
For correct analysis of sequencing data, it is necessary to follow the file format for individual samples. For each sample to be analysed you need to create Part1 file and Part2 file. See [Pattern](https://github.com/PavSuch/NextDom/tree/main/Example/Pattern) for input files.

The input files are divided into two subfolders, Part1 and Part2. These subfolders contain files from all of your samples.



The input files are divided into two subfolders, Part1 and Part2.

### Part1

Header of Part1 files:
```
Software	Software
Project Name:	SampleName_sufix
Date/Time:	DD.MM.RRRR HH:MM:SS

Index	Pos	A#(F;R)	C#(F;R)	G#(F;R)	T#(F;R)	
```
### Part2
Header of Part2 files:
```
Software	Software
Project Name:	Sample_ProjectName
Date/Time:	DD.MM.RRRR HH:MM:SS

Index	Chrom	Pos	Coverage	Alt	Ref#(F;R)	Alt#(F;R)	Alt%	A#(F;R)	C#(F;R)	G#(F;R)	T#(F;R)	Overall Score	Mutation Call: Genomic	Mutation Call: Relative To mRNA	Function	Gene	Amino Acid Change
```

## Homepage of Application

![HomeScreen](https://github.com/PavSuch/NextDomSource/blob/main/TutorialPicture/Tutorial1.png)
* **Path to RUN**: Path to folder with Part1 and Part2 subfolders
* **Name of RUN**: Name of Run will be use as Prefix of result
* **Path to Save**: Path to folder for creating results
* **Limits**: LoD - Limit of Detection relevant variant call LoQ - Limit of Quantitation

* **Save as**: 

    * xlsx - One excelfile with samples as sheets 

    * csv - Creating subfolders with result samples files
* **Define range of Sheets**
* **Load matrix**:  Path to the csv file created by Create Set of Thresholds application

## Application run


