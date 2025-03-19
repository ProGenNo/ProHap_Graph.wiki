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

### Proteoform
A unique protein sequence encoded by a transcript and a haplotype. Canonical proteoforms do not have an edge to a haplotype node.
* `id`: Artificial identifier (string)
* `sequence`: Full sequence of the protein (string)
* `length`: Length of the protein sequence (string)
* `cDNA_changes`: Changes in the cDNA sequence, delimited by semicolon, in the order matching the order of variant nodes connected to the corresponding haplotype (string, '-' for canonical proteoform)
* `protein_changes`: Changes in the protein sequence, delimited by semicolon, in the order matching the order of variant nodes connected to the corresponding haplotype (string, '-' for canonical proteoform)
* `reading_frame`: Reading frame used for the translation of the protein (integer: 0, 1, or 2; -1 for canonical proteoforms)
* `splice_sites_affected`: Index of the splice sites affected by variants (array of integers; '-' if none affected)
* `start_aa`: Position of the initial M residue in the sequence (if greater than 0, the translation of the 5' UTR is included) (integer)
* `start_lost`: Has the start codon been altered by a variant (boolean, 0 or 1)

### Peptide
Peptide sequence that has been matched to at least one spectrum in this database.
* `id`: Artificial peptide identifier (string)
* `sequence`: Peptide sequence without modifications (string)
* `length`: Length of the peptide sequence (integer)
* `pep_class_1`: Classification of the peptide per covered variation (e.g., "canonical", "single-variant", see [this paper](https://doi.org/10.1093/gigascience/giad093) for details) (string)
* `pep_class_2`: Classification based on the uniqueness of mapping to protein sequences (e.g., "protein-specific", "multi-gene", see [this paper](https://doi.org/10.1093/gigascience/giad093) for details) (string)
* `pep_changes`: Changes in the peptide sequence due to variation, delimited by semicolon (string, '-' for canonical peptides)

### Spectrum
A mass spectrum that has been matched to a peptide
* `id`: Artificial identifier (string)
* `fraction_id`: Name of the raw file containing the spectrum (string)
* `title`: Title of the spectrum within the raw file (string)
* `precursor_intensity`: Intensity value of the precursor (float, -1 if unknown)
* `precursor_mz`: M/Z value of the precursor (float, -1 if unknown)
* `retention_time`: Chromatographic retention time of the precursor (float, -1 if unknown)
* `frag_technique`: Fragmention used in the experiment (e.g., HCD, CID) (string)
* `spectrometer`: Name of the instrument used in the experiment (string)
* `proteases`: Name of the proteases used (string)

### Sample 
Biological sample from which spectra have been measured
* `id`: Sample identifier as per the SDRF file (string)
* `individual_age`: Age of the donor (integer)
* `individual_seq`: Sex of the donor (string)
* `phenotype`: Description of the donor's phenotype (string)
* `tissue_name`: Tissue the sample was taken from (string)
* `pride_project_accession`: Identifier of the project in the PRIDE database (string)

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
* `frequency`: Frequency of the proteoform encoded by the given haplotype and the given transcript (see explainer below) (float)

![Database diagram](https://github.com/ProGenNo/ProHap_Graph/blob/c0cb7d5adcb64e358e576006d58bbbe771867553/docs/ProHap_Frequency_explainer.svg)

### (Proteoform)--[ENCODED_BY_HAPLOTYPE]--(Haplotype)
* This edge has no properties

### (Proteoform)--[ENCODED_BY_TRANSCRIPT]--(Transcript)
* This edge has no properties

### (Peptide)--[MAPS_TO]--(Proteoform)
* `position`: Position of the first residue of this peptide within the proteoform sequence, indexed from 0 (integer)
* `matching_variants`: Indexes of variants in the proteoform that map to the peptide (array of integers, '-' for canonical peptides)

### (Peptide)--[MATCHED_TO]--(Spectrum)
Properties of this edhge may vary based on the current implementation, and which quality measures are used
* `id`: Identifier of the peptide-spectrum match (string)
* `posterior_error_probability`: PEP of the match (float)
* `q_value`: Q value of the match (lowest FDR threshold at which this PSM would still pass) (float)
* `rt_Abs_error`: Difference between the predicted and observed retention time (float)
* `USI`: The Universal Spectrum Identifier (string)

### (Spectrum)--[MEASURED_FROM]--(Sample)
* This edge has no properties