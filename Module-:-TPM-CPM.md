# Module : TPM/CPM

This module estimate size factor for all cells.


* **Internal name :** TPM  CPM
* **Avalaible :** local mode

* **Input Ports :** 
  *  matrix : filtered expression matrix (tsv)
  *  cells : filtered cells metadata (tsv)
  * genes : features metadata (tsv)


* **Output Ports** :
  * cellsoutput : normalized cells metadata (tsv)

* **Optional parameters :** 

Parameter | Type | Description | Default Value  
|---|---|---|---|
mode | string | Use Endogenous or Nuclear genes | Endogenous 
color_by | string | Name of the column to use for cell plotting   | Condition
length_correction | boolean | Weither to correct for feature length or not before plotting (increase computation time) | False
mode | string | Consider Endogenous or Nuclear genes | Endogenous

* **Configuration example**

```    
<step id="normalization" skip="false">
        <module>TPM</module>
        <parameters>
           <parameter>
              <name>mode</name>
              <value>Endogenous</value>
           </parameter>
        </parameters>
</step>
```