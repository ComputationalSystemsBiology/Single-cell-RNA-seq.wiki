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
norm_threshold | float | Minimal probability to observe fitting value distribution under Gaussian assumption (Shapiro test), optimal value should be between 0.01 and 0.0001 | 0.01
rounding | int | Magnitude of total count rounding when resampling reads (10000 is appropriate for SmartSeq data, 100 is better for Drop-Seq data) | 10000
n_cores | int | Number of threads used for saturation analysis | 2
prop_mt | float | Maximum proportion of reads mapping to mitochondrial features | 0.1  
prop_sp | float | Maximum proportion of reads mapping to exogenous features | 0.5
nb_filters | int | Minimum number of failures triggering removal | 1

 * **Configuration example**

```    
<step id="QC" skip="false">
	<module>saturation-filtering</module>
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

For each cell, the module produces a saturation plot. Briefly, considering count for a cell, the module resamples increasing number of reads and count the number of unique feature detected. Then it fits a Michaelis-Menten model to the measured values. The measured value are plotted in blue and the model is plotted in brown.
After this sampling two main profiles can be observed :
![unsaturated](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/Saturation_curve_v21.png)

unsaturated cell

![Saturated](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/Saturation_curve_v22.png)

saturated cell


The module excludes unsaturated cells and keeps saturated ones (most of the information from saturated cells has been captured, whereas unsaturated cells miss a piece of information). 

### Evaluation of model fitting and misfit removal

In order to evaluate goodness of fit of the model, the module calculate the amount of variance from the measured values explained by the model (i.e. r-squared of a linear model where predictive value is the measured value and predicted value is the model value). The model is plotted on a goodness of fit plot :

![FittingPlot](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/FittingPlot.png)

Considering that model would be fitted for the majority of cells, we expect the distribution of this values to be "nearly Gaussian" :

![densityFiltered](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/densityFiltered.png)

Misfits are expected to be outliers showing lesser values (see distribution plot below), thus cells showing lesser value are removed one by one, until Shapiro's test returns sufficient probability under Gaussian assumption.

![densityAll](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/densityAll.png)

Shapiro's P-values show an increase of several order of magnitudes after some removals (see p-value as a function of number of removals below). This increase indicates "nearly Gaussian" distribution.

![probaPlot](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/gaussianProbability.png)

The module also plot goodness of fit as a function of Michaelis Menten model maximum, before and after outliers depletion. This allow for visual inspection of the process.

![qualityAll](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/qualityAll.png)
![qualityFiltered](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/qualityFiltered.png)

### Scatter Plot

After cleaning data, the module produces two scatter plot, showing all cells in term of number of feature (y-axis) and number of reads (x-axis).

![Raw_Cellplot](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/Raw_Cellplot2.png)

The first one, show all cells, the ones in red are those being eliminated.

![Filtered_cellplot](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Images/Filtered_cellplot2.png)

The second one shows cells remaining after filtering.
At the end of the filtering, cells should behave like a mixture of gaussian, i.e. you can wrap them in a given number of ellipses.