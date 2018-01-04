# Module : Clustering with seurat

This module cluster cells using given algorithm.


* **Internal name :** clustering-seurat
* **Avalaible :** local mode
* **Input Ports :** 
  *  matrix : filtered expression matrix (tsv)
  *  cells : normalized cells metadata (tsv)
  *  genes : genes metadata (tsv)

* **Output Ports** :
  * genesoutput : genes metadata (tsv) (completed with booleans indicating usage or not)
  * cellsoutput : normalized cells metadata (tsv) (completed with clusters)

* **Optional parameters :** 

  * Parameters for data correction

Parameter | Type | Description | Default Value  
|---|---|---|---|
normalize | boolean | weither to normalize data or not | True 
scale | boolean | weither to scale data or not  | True

  * Parameters for gene filtering on expression

Parameter | Type | Description | Default Value  
|---|---|---|---| 
detection_threshold | int | Minimum number of count to consider a gene as detected | 10
ncells | float | Number of detection needed to keep a gene| 0

  * Parameters for gene filtering on variability

Parameter | Type | Description | Default Value  
|---|---|---|---|
hvg_method | text | Method for Highly variable genes detection : must be one of scran, seurat or none (no filtering) | none
low_mean | float | Minimum mean logtransformed expression value to keep a gene | 0.01
high_mean | float | Maximum mean logtransformed expression value to keep a gene | 5
var | float | Minimum variability (as Z-score for Seurat or biological component for scran) to keep a gene | 1
use_spike | boolean| oolean weither to use or not spikes (only used with scran algorithm) | True

  * Parameters for Jackstraw randomizations

Parameter | Type | Description | Default Value  
|---|---|---|---|
nreplicate | int | Number of jackstraw repeats| 100
proportion | float |  Proportion of random features at each jackstraw iteration | 0.1
significativity | float | Significativity threshold for a principal component under jackstraw testing | 0.05
score_threhsold | float | Significativity threshold for a gene on one component under jackstraw testing | 0.00001


Parameter | Type | Description | Default Value  
|---|---|---|---|
resolution| float | Resolution parameter for clustering | 0.8
k | int | Number of nearest neighbours to consider | 30
k_scale | int | Granularity option for k | 25
algorithm | text | Which clustering algorithm to use : must be one of Louvain, Louvain.multilevel, or SLM | SLM
sparse | Boolean | Weither to use sparse matrix to store graph (recommanded for 10X data) | False


 * **Configuration example**

```    
<step id="Clustering" skip="false">
	<module>clustering-seurat</module>
	<parameters>
		<parameter>
			<name>hvg_method</name>
			<value>none</value>	
		</parameter>
	  </parameters>
</step>
```


## Interpreting output files

Coming soon