# Tutorial Using Included Example Data

The example data is included in the ```example-data``` directory.

```bash
ls example-data
```

We include a BCF file (```allpops.bcf```) that consists of 50 individuals from 3 simulated populations. Sequence data were simulated to 0.5x and genotype likelihoods were estimated using [angsd](https://www.popgen.dk/angsd/index.php/ANGSD). 

```fst-gl``` requires VCF/BCF files that contain Phred-scaled genotype likelihoods stored in the PL field. A tab delimited file that describes what population each individual belongs to is also required to be supplied by the ```--pop-file``` option. The first column of the pop file specifies the individual sample ID that is stores in the VCF file and the second is the population that individual belongs to.

```bash
head -n 3 example-data/popfile.txt
```
```
p0_593  p0
p0_869  p0
p0_936  p0
```
