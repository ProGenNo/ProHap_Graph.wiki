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

### Variant
Represents a genetic variant from the panel used to create the ProHap database
* `id`: Identifier of the variant in the format _chromosome:position:ref>alt_ (string)
* `location`: Position of the first base of the variant locus on the chromosome (integer)
* `ref`: Reference allele sequence (string)
* `alt`: Alternative allele sequence (string)
* `overlapping_peptide`: A peptide encoded by the alternative allele is matched to a spectrum in the database (boolean)

### Haplotype
A unique combination of variants observed in the ProHap database. This node does not carry any data - information on the haplotype (e.g., order of variants, variant consequences, etc.) is contained in the edges and neighboring nodes.



# Relationships

### (Transcript)--[TRANSCRIPT_OF]--(Gene)
* This edge has no properties

### (Transcript)--[INCLUDES_EXON]--(Exon)
* `exon_number`: Order of the corresponding exon in the transcript (integer)

### (Variant)--[VARIANT_MAPS_TO]--(Gene)
* This edge has no properties

### (Haplotype)--[INCLUDES_ALT_ALLELE]--(Variant)
* `var_order`: Order of the variant in the haplotype, from 5'-most to 3'-most (integer)
* `var_type`: Consequence of the variant within the protein haplotype, can have the following values
    - _SAV_: single amino acid substitution
    - _synonymous_: does not encode an amino acid change
    - _stop\_lost_: SNP altering a stop codon
    - _stop\_gained_: SNP introducing an early stop codon
    - _frameshift_: variant introduces a frameshift
    - _inframe\_indel_: in-frame insertion or deletion
    - _splice\_variant_: variant occurring at a splice site
    - _*\_after\_fs_: variant type as above, but occurring downstream of a frameshift

### (Haplotype)--[HAPLO_FORM_OF]--(Transcript)
* `frequency`: Frequency of the proteoform encoded by the given haplotype and the given transcript (see explainer below)

![Database diagram](https://github.com/ProGenNo/ProHap_Graph/blob/b2bd56ebbd1e5fa45840a97cf4abf814db323d3b/docs/ProHap_Frequency_explainer.svg)