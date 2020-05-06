Welcome to the PALM wiki!

* * *
**05/06/2020:** Documentation is still in development. Please raise issues [here on GitHub](https://github.com/35ajstern/palm/issues) (rather than my email) if you have any suggestions or run into any issues.
* * *


# PALM, At A Glance 

PALM (Polygenic Adaptation Likelihood Method) is a method for estimating & testing adaptation of complex traits using a combination of population genetic data and GWAS summary statistics.

Broadly, PALM relies on two types of data:
* Genealogies/coalescence times at SNPs/markers of interest
* GWAS summary statistics (sumstats)

The typical pipeline for running PALM looks like this, at a glance:

1. [Get coalescence times](https://github.com/35ajstern/palm/wiki/1.-Getting-coalescence-times) for SNPs/markers
2. [Calculate SNP likelihoods](https://github.com/35ajstern/palm/wiki/2.-SNP-likelihoods) using `lik.py` (these are functions of *s*, the selection coefficient of the SNP)
3. [Format sumstats and organize files](https://github.com/35ajstern/palm/wiki/3.-Metadata-&-input-organization-format) for PALM.
4. [Run PALM](https://github.com/35ajstern/palm/wiki/4.-Running-PALM) on likelihoods + GWAS using `palm.py`

