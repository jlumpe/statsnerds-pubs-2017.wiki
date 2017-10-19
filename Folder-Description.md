# Contents of `/data/buds/statsnerds/`

## `data/`

* `TWIST_mutations.pkl`
  * TWIST results
  * pickled list of tuples (residue number, codon)
* `mapped_headers.txt`
  * list of headers from MiSeq reads that aligned to the screen result barcodes
* `barcode_map_v1.pkl`
  * Pickle file of barcode dictionary, version 1
  * Low quality draft dictionary
  * Format is `barcode` -> `(residue_index, codon)`
  * Example: `'ATGTAGCTAGTCAGTCAC', (4, 'CTA')`.
  * In newer pickle format, requires Python 3 (sorry).

## `barcode/`

* `asyn_wt_dna.txt`
  * Text file of alpha-Synuclien wild-type DNA sequence
* `translate_dna.pkl`
  * Pickled dictionary mapping DNA codons to amino acid letter codes.
* `translate_rna.pkl`
  * Pickled dictionary mapping RNA codons to amino acid letter codes.
* `fastq/`
  * `Undetermined_S0_L001_R?_001.fastq`
    * Original barcode sequencing data FASTQ files 1-3.
  * `R?_sample200x.fastq`
    * Subsampled versions of above. Randomly subsampled approximately 1 in 200 reads from each (the same combination was taken from each file so they still match up).

## `notebooks/`

* `barcode_read_processing_example.ipynb`
  * Example notebook that reads in a subset of read triplets from 3 files in parallel and calculates mean quality scores for them.