# X-chromosome inactivation analysis 

# Generation of parameter estimates using a reference cohort
  * For samples within the selected reference cohort or another version of GTEx cohort used (The cohort used in this study corresponds to GTEx v7 and hg19 results) , follow all the steps outlined in step 2 (parts (a) and (b)) of the README.md. 

  * This will generate the CVAC (Computed Variant Allele Counts) using DNA and RNA sequencing data for your reference cohort used. The final file should like like this. Combine the individual CVAC files generated to one CVAC files across all the samples in your reference cohort. Filter this file to include only positions that have a depth (See DP column below) to include only positions that have greater than 3 reads. This is done so the model has enough data to generate a distribution. If the reference cohort used is sequenced using high coverage data (>100x at all target positions), this threshold can be increased accordingly. 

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
   * An example of the CVAC file generated using the GTEX reference cohort is provided within the examples directory: 
     GTEX_CVAC_for_parameter_estimate_generation.txt. This file is then be supplied as input to the following scripts located within the examples 
     directory
     * paramter_estimation_pos_specific_bb.R  - The script will generate parameter estimates for every position within the CVAC file using a GAMLSS 
       model to fit a beta binomial distribution for allelic counts present for every position present within the reference cohort. The distribution 
       takes into account the allelic counts for a given position across N samples and generates a beta binomial distribution represented using 
       parameter estimates; muhat and sigmahat for the given position 
     * paramter_estimation_gene_specific_bb.R - The script will generate parameter estimates for every gene within the CVAC file using a GAMLSS model 
       to fit a beta binomial distribution for allelic counts for positions within a given gene in the reference cohort. The distribution takes into
       account the allelic counts for a given gene present in N samples (Notice, for gene model , we sampling positions across the cohort for a given 
       gene, for the position model above, we were sampling positions across the samples) 
     * paramter_estimation_global_model.R - The script takes as input the CVAC file for the reference cohort generated above and randomly samples 2000 
       positions to generate parameter estimates used to define a global model. These parameter estimates are used as a proxy for the position and gene  
       models when an incoming sample being tested for X-skew consists of a position or gene for which the reference cohort does not have parameter 
       estimates generated owing absence of depth of coverage at that location within the reference cohort. 
