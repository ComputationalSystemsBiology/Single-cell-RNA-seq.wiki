# Module : Umi whitelist

Identify correct cell barcodes, for umi-based protocols.

* **Internal name :** umi_whitelist
* **Avalaible :** local mode

* **Input Ports :** 
  * fastq
  * bc_pattern : Cellular barcode pattern (identifies bases position) - N = UMI position (required) ; C = cell barcode position (optional) ; X = sample position (optional)

* **Output Ports** :
  * whitelist_umi: text file with a list of correct cell barcodes (whitelist.txt)

* **Optional parameters :** 
none

More info: https://github.com/CGATOxford/UMI-tools/blob/master/doc/Single_cell_tutorial.md - look for "umi whitelist"