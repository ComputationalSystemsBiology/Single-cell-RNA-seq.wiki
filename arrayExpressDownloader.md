# Downloader For Array Express Website

Just run the program giving it the accession of an experiment (for example : E-MTAB-2600).

```
arrayExpressDownloader.sh E-MTAB-2600
```

In the directory from where it is launch, it writes a .info file gathering infos on the experiment.
It creates a "Reads" directory, where samples are downloaded and compress to bz2.



(should be robust to variations in experiments, as it uses the REST API of Array Express)