Welcome to the ProHap Graph wiki! This page will detail all the properties of the elements (nodes and relationships) in the graph.

# Nodes

### Gene
Represents the gene record as retrieved from Ensembl.
* `id`: Gene identifier in Ensembl (string)
* `name`: Gene name as per Ensembl (string, '-' if missing)
* `version`: Version of the Ensembl record (integer)
* `bp_from`: Position of the first base on the chromosome (integer)
* `bp_to`: Position of the last base on the chromosome (integer)
* `chrom`: Name of the chromosome (string)
* `strand`: Forward or reverse strand ("+" or "-")
* `biotype`: Biotype as annotated by Gencode (see [this page](https://www.gencodegenes.org/pages/biotypes.html) for details) (string)
* `matched_vars`: Number of variants where the alternative allele encodes at least one peptide matched to a spectrum in the database (integer)
* `total_peptides`: Total number of peptides encoded by this gene that are matched to a spectrum in the database (integer)
* `variant_peptides`: Number of variant peptides encoded by this gene that are matched to a spectrum in the database (integer)
* `total_proteoforms`: Total number of proteoforms (unique protein sequences) possibly encoded by this gene (integer)

### Transcript
Represents the transcript record as retrieved from Ensembl
* `id`: Transcript identifier in Ensembl (string)
* `version`: Version of the Ensembl redord (integer)
* `biotype`: Biotype as annotated by Gencode (see [this page](https://www.gencodegenes.org/pages/biotypes.html) for details) (string)
* `start`: List of positions along the cDNA sequence where a canonical start codon (ATG) is annotated (array of integers)
* `stop`: List of positions along the cDNA sequence where a canonical stop codon is annotated (array of integers)
* `cDNA_sequence`: Full cDNA sequence of the transcript (string)
* `MANE_select`: Is the transcript labelled as [MANE Select](https://www.ncbi.nlm.nih.gov/refseq/MANE/) (boolean, 1 or 0)
* `Ensembl_canonical`: Is the transcript labelled as [Ensembl Canonical](https://mart.ensembl.org/info/genome/genebuild/canonical.html) (boolean, 1 or 0)

### Exon
Represents the Exon record as retrieved from Ensembl
* `id`: Exon identifier in Ensembl (string)
* `bp_from`: Position of the first base on the chromosome (integer)
* `bp_to`: Position of the last base on the chromosome (integer)

# Relationships

### (Transcript)--[TRANSCRIPT_OF]--(Gene)
* This edge has no properties

### (Transcript)--[INCLUDES_EXON]--(Exon)
* `exon_number`: Order of the corresponding exon in the transcript (integer)
