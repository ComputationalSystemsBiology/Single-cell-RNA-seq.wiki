Assign reads to genes.

* **Internal name :** featurecounts
* **Avalaible :** local mode

* **Input Ports :** 
  * annotation_gtf
  * mapper_results_sam
 
* **Output Ports** :
  * text_txt: text file with a list reads/UMI that have been successfully assigned to a gene.

* **Optional parameters :** 
  * format: file format of input alignment - SAM or BAM (default: SAM)


More info: http://bioinf.wehi.edu.au/featureCounts/
and https://github.com/CGATOxford/UMI-tools/blob/master/doc/Single_cell_tutorial.md (step 5)