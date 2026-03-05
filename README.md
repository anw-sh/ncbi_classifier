# NCBI classifier for QIIME2
Date: **04-03-2026**

A prokaryotic classifier generated from [NCBI's RefSeq Nucleotide DB](https://www.ncbi.nlm.nih.gov/refseq/targetedloci/) (only 16S rRNA gene sequences), to perform taxonomical classification in QIIME2 pipeline.

- Resource: [Q2 Forum](https://forum.qiime2.org/t/using-rescript-to-compile-sequence-databases-and-taxonomy-classifiers-from-ncbi-genbank/15947)
- QIIME2 version: 2024.10.1 
- scikit-learn version: **1.4.2**
- [RESCRIPt](https://github.com/bokulich-lab/RESCRIPt) (inbuilt): 2024.10.0

Performed on *AMD_WS*. System Configuration...

- RAM: 250 GB
- Processor: AMD EPYC 7452 (Dual CPUs)
- Core/Threads: 32/64 x 2: 128
- OS: Ubuntu 24.04.03 LTS
- Working directory: `/hdd_8tb/DBs/q2_ncbi`

## Download Data
Data [query](https://www.ncbi.nlm.nih.gov/nuccore?term=33175%5BBioProject%5D+OR+33317%5BBioProject%5D)
```bash
(qiime2)$ qiime rescript get-ncbi-data --p-n-jobs 8 --p-query '33175[BioProject] OR 33317[BioProject]' --o-sequences ncbi_refseq_unfilt.qza --o-taxonomy ncbi_refseq_tax_unfilt.qza
# Completed in <5 mins
```
## Remove short sequences
Thresholds: 900 for *Archaea*, 1200 for *Bacteria*
```bash
(qiime2)$ qiime rescript filter-seqs-length-by-taxon --i-sequences ncbi_refseq_unfilt.qza --i-taxonomy ncbi_refseq_tax_unfilt.qza --p-labels Archaea Bacteria --p-min-lens 900 1200 --o-filtered-seqs ncbi_refseqs.qza --o-discarded-seqs ncbi_refseqs_discarded.qza
# Within a minute
```
Checked the `...discarded.qza`, nothing was discarded.

## Filter taxa from Taxonomy
Remove the discarded sequence IDs from taxonomy file [(Optional, as there were no shorter sequences than the provided thresholds)]{.small}
```bash
(qiime2)$ qiime rescript filter-taxa --i-taxonomy ncbi_refseq_tax_unfilt.qza --m-ids-to-keep-file ncbi_refseqs.qza --o-filtered-taxonomy ncbi_refseqs_taxonomy.qza
# Within a minute
```

## Generate and evaluate classifier
```bash
(qiime2)$ qiime rescript evaluate-fit-classifier --i-sequences ncbi_refseqs.qza --i-taxonomy ncbi_refseqs_taxonomy.qza --o-classifier ncbi_refseqs_classifier_04032026.qza --o-evaluation ncbi_refseqs_classifier_evaluation.qzv --o-observed-taxonomy ncbi_refseqs_predicted_taxonomy.qza --p-n-jobs 24
# Completed in 30 mins
```
Outputs:

- Classifier: [**ncbi_refseqs_classifier_04032026.qza**](https://mega.nz/file/0PIVTbgb#5QSyVU4Z7qamdP-XK7FtSg1qhApAm1jukpGi5JVoaxc)
- Evaluation: *ncbi_refseqs_classifier_evaluation.qzv*
- Taxonomy: *ncbi_refseqs_predicted_taxonomy.qza*

`F-Measure` is **1** till Genus level, and **~0.95** at Species level.

> All downloads are in [data](./data) directory.  
> Alternative download link: [MEGA](https://mega.nz/folder/taYHkAIK#VaXHt52OTI7abwKy5aAH8w)