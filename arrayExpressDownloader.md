# Downloader For Array Express Website

Just run the program giving it the accession of an experiment (for example : E-MTAB-2600).

```
arrayExpressDownloader.sh E-MTAB-2600
```

In the directory from where it is launch, it writes a .info file gathering infos on the experiment.
It creates a "Reads" directory, where samples are downloaded and compress to bz2.



(should be robust to variations in experiments, as it uses the REST API of Array Express)

## Note concerning files size

As a first estimate for __smart-seq__ data you should consider 750M by file. Considering 2 files by cell, thus the space required by one experiment would be 1.5 Go times the number of cells.