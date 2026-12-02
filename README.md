This code is for the analysis of canalicular MRP2 expression as described in the paper Xiong et al. Selective inhibition of conventional Protein Kinase C prolongs survival and restores liver function in sepsis. 10.1016/j.phrs.2025.107581

The code take Z-stacks of liver tissue as described in the above publication. It assumes staining of nuclei (DAPI), MRP2 (DY-636) and Actin (Alexa Fluor 488).

The outputs are tables with the staining intensity  in, and shape of the identified MRP2 hotspots in canaliculi.

The code needs a version of JIPipe (www.jipipe.org) to be displayed and ran. JIPipe is a plugin for graphical macro construction in ImageJ, 
see Gerst, R., Cseresnyés, Z. & Figge, M.T. JIPipe: visual batch processing for ImageJ. Nat Methods 20, 168–169 (2023). https://doi.org/10.1038/s41592-022-01744-4

The code was latest checked for compatibility with JIPipe v6.0.0
