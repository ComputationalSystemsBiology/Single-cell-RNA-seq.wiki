# Module : saturation-filtering

This module allow removal of bad quality cells from dataset based on saturation.


* **Internal name :** saturation-filtering
* **Avalaible :** local mode
* **Input Ports :** 
  *  matrix : initial count matrix (tsv)
  *  cells : initial cells metadata (tsv)
  *  genes : genes metadata (tsv)

* **Output Ports** :
  * completcellsoutput : initial cells metadata (tsv) (completed with quality metrics)
  * matrixoutput : filtered count matrix (tsv)
  * cellsoutput : filtered cells metadata (tsv)

* **Optional parameters :** 

Parameter | Type | Description | Default Value  
|---|---|---|---|
plot_option | string | Option for plots generation: All  all plot, Dots only scatter plots,  Saturation only saturation plots | All
detection_threshold | integer | Minimal number of reads to consider a feature as detected | 10  
expression_option | string | Type of feature to consider (Endogenous, Nuclear or All)  | Endogenous  
saturation_threshold | float| Minimal saturation (0.7 seem appropriate for most experiment) | 0.7
norm_threshold | float | Minimal probability to observe fitting value distribution under Gaussian assumption (Shapiro test) | 0.01
rounding | int | Magnitude of total count rounding when resampling reads (10000 is appropriate for SmartSeq data, 100 is better for Drop-Seq data) | 10000
n_cores | int | Number of threads used for saturation analysis | 2
prop_mt | float | Maximum proportion of reads mapping to mitochondrial features | 0.1  
prop_sp | float | Maximum proportion of reads mapping to exogenous features | 0.5
nb_filters | int | Minimum number of failures triggering removal | 1

 * **Configuration example**

```    
<step id="QC" skip="false">
	<module>scqualitychecking01</module>
	<parameters>
		<parameter>
			<name>plot_option</name>
			<value>Dots</value>	
		</parameter>
		<parameter>
			<name>reads_threshold</name>
			<value>500000</value>	
		</parameter>
		<parameter>
			<name>expression_threshold</name>
			<value>1500</value>	
		</parameter>
	  </parameters>
</step>
```


## Interpreting output files

### Saturation Plots

For each cell, the module produces a saturation plot. Briefly, considering count for a cell, the module resamples increasing number of reads and count the number of unique feature detected. 
After this sampling two main profiles can be observed :
![unsaturated](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/Saturation_curve_1.png)
unsaturated cell
![Saturated](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/Saturation_curve_2.png)
saturated cell


The idea is to exclude unsaturated cells and keep saturated ones, for most of the information from saturated cells has been captured, whereas unsaturated cells miss a piece of information. 

### Scatter Plot

After cleaning data, the module produces two scatter plot, showing all cells in term of number of feature (y-axis) and number of reads (x-axis).

![Raw_Cellplot](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/Raw_Cellplot.png)

The first one, show all cells, and filtering threshold. Cells in red are those being eliminated.

![Filtered_cellplot](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/Filtered_cellplot.png)

The second one shows cells remaining after filtering.
At the end of the filtering, cells should behave like a mixture of gaussian, i.e. you can wrap them in a given number of ellipses.