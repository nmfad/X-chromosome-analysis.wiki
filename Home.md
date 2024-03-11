# X-chromosome inactivation analysis 

# Generation of parameter estimates using a reference cohort
  * For samples within the selected reference cohort or another version of GTEx cohort used (The cohort used in this study corresponds to GTEx v7 and hg19 results) , follow all the steps outlined in step 2 (parts (a) and (b)) of the README.md. 

  * This will generate the CVAC (computed variant allele counts) using DNA and RNA sequencing data for your reference cohort used. The final file should like like this. Combine the individual CVAC files generated to one CVAC files across all the samples in your reference cohort. Filter this file to include only positions that have a depth (See DP column below) to include only positions that have greater than 3 reads. This is done so the model has enough data to generate a distribution. If the reference cohort used is sequenced using high coverage data (>100x at all target positions), this threshold can be increased accordingly. 

  * The final CVAC file should be tab delimited with the following columns. 
     * CHR:POS  - position for which parameter estimates need to be generated in the format (chrX:2000)
     * REF - reference allele at that position 
     * ALT - alternate allele at that position  
     * Ref_count - counts of reference alleles at that position within the RNA-seq data
     * Alt_count - counts of alternate alleles at that position within the RNA-seq data
     * DP - depth at the given position (sum of Ref_count and Alt_count columns) 
     * Alt_Allele_Freq - Alt_count/DP 
     * Ref_Allele_Freq - Ref_count/DP
     * SAMPLE - name of the sample 
     * GENE  - Gene name
     An example of the CVAC file generated using the GTEX reference cohort is provided within the examples directory: 
     GTEX_CVAC_for_parameter_estimate_generation.txt 

  * 
