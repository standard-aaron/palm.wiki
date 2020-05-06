Welcome to the PALM wiki!

PALM (Polygenic Adaptation Likelihood Method) is a method for estimating & testing adaptation of complex traits using a combination of population genetic data and GWAS summary statistics.

Broadly, PALM relies on two types of data:
1. Genealogies/coalescence times at SNPs/markers of interest
2. GWAS summary statistics (sumstats)

The typical pipeline for running PALM looks like this, at a glance:

0. Run `Relate` (`SampleBranchLengths.sh`) on SNPs/markers of interest
1. Extract coalescence times from SNPs using `coal.py`
2. Calculate SNP likelihoods using `lik.py` (these are functions of *s*, the selection coefficient of the SNP)

2 $$\frac{1}{2}$$. Format sumstats and organize files for PALM.
3. Run PALM on likelihoods + GWAS using `palm.py`

Note that there are also non-trivial steps involved 