# VaxinPAD: Computer-Aided Prediction of Antigen Presenting Cell Modulators for Designing Peptide-Based Vaccine Adjuvants

VaxinPAD is a computational web server developed for the prediction and design of immunomodulatory peptides that can activate antigen presenting cells.

These immunomodulatory peptides are referred to as A-cell epitopes because they can activate antigen presenting cells such as dendritic cells and macrophages, leading to downstream activation of adaptive immune responses. VaxinPAD helps researchers identify and design peptide-based vaccine adjuvants using machine learning-based prediction models.

Web Server: http://webs.iiitd.edu.in/raghava/vaxinpad/



## Citation

Nagpal, G., Chaudhary, K., Agrawal, P., and Raghava, G. P. S. Computer-aided prediction of antigen presenting cell modulators for designing peptide-based vaccine adjuvants. Journal of Translational Medicine, 16, 181, 2018.
https://doi.org/10.1186/s12967-018-1560-1

This tool and dataset is also available on Zenodo at https://doi.org/10.5281/zenodo.20179832



## About the Research

Peptide-based subunit vaccines are safer than live or inactivated whole-organism vaccines, but they are often weakly immunogenic on their own. To improve immune response, vaccine formulations require adjuvants that can activate innate immunity.

Antigen presenting cells, especially dendritic cells and macrophages, play a central role in vaccine adjuvant activity. Immunomodulatory peptides can activate these antigen presenting cells through innate immune receptors such as pattern recognition receptors.

VaxinPAD was developed to predict and design such immunomodulatory peptides, called A-cell epitopes, that may serve as peptide-based vaccine adjuvants.

Data Compilation: Experimentally validated immunomodulatory peptides were collected from patents and literature. After filtering, the final positive dataset contained 304 A-cell epitopes of length 3 to 30 residues. The negative dataset contained 385 endogenous human serum peptides considered as non-epitopes.

Methodology: VaxinPAD uses support vector machine-based models trained on sequence-derived peptide features such as amino acid composition, dipeptide composition, binary profiles, terminal residue features, and MERCI motif information.



## Key Features

### 1. A-Cell Epitope Prediction

Predictive Modeling: Allows users to submit peptide sequences and predict whether they are likely to be immunomodulatory A-cell epitopes.

Amino Acid Composition Model: The amino acid composition-based model achieved 93.30% accuracy with MCC 0.87 on the training dataset.

Dipeptide Composition Model: The dipeptide composition-based model achieved 94.84% accuracy with MCC 0.90 on the training dataset.

Hybrid Model: The best hybrid model combining dipeptide composition and motif occurrence achieved 95.71% accuracy with MCC 0.91 on the training dataset.

Independent Validation: The best hybrid model achieved 95.00% accuracy with MCC 0.90 on the independent dataset.



### 2. Sequence and Motif-Based Analysis

Residue Preference: The study found that residues such as arginine, isoleucine, valine, and tryptophan were more abundant in A-cell epitopes compared to non-epitopes.

Terminal Preference: Two-sample logo analysis showed that arginine, valine, and isoleucine were preferred at terminal positions of A-cell epitopes.

Motif Analysis: MERCI was used to identify motifs exclusively present in A-cell epitopes.

Rare Motif Occurrence: Rare tripeptides, tetrapeptides, and pentapeptides were found to occur more frequently in A-cell epitopes than in non-epitopes.



### 3. Integrated Web-Bench

Prediction Module: Allows users to predict whether submitted peptide sequences are A-cell epitopes or non-epitopes.

Analogs Module: Generates all possible single-residue substitution analogs of a query peptide and predicts their immunomodulatory potential.

Protein Adjuvants Module: Scans a full-length protein sequence using a user-defined window size to identify immunomodulatory peptide regions.

Dataset Module: Provides access to experimentally collected immunomodulatory peptide sequences used in the study.

Peptide Design Utility: Helps users enhance or reduce the predicted immunomodulatory potential of peptide sequences.



## Applications

Peptide-Based Vaccine Adjuvant Design: VaxinPAD can help identify short immunomodulatory peptides that may function as vaccine adjuvants.

Subunit Vaccine Development: The tool can support the design of peptide-based subunit vaccines by identifying adjuvant-like peptide sequences.

Innate Immunity Research: VaxinPAD can assist in studying peptides that activate antigen presenting cells and innate immune receptors.

Immunomodulatory Peptide Discovery: The prediction module can be used to screen peptide libraries for A-cell epitope candidates.

Protein Scanning: The protein adjuvants module can identify immunomodulatory regions within larger proteins.

Peptide Optimization: The analogs module can help design peptide variants with improved predicted immunomodulatory activity.



## Contact and Authors

Prof. Gajendra P. S. Raghava  
Corresponding Author  

Email: raghava@iiitd.ac.in  

Centre for Computational Biology  
Indraprastha Institute of Information Technology Delhi  
Okhla Industrial Estate, Phase III  
New Delhi, India  



## Support

This work was supported by the Council of Scientific and Industrial Research and the Department of Biotechnology, Government of India.

The authors also acknowledge support from the Open Source Drug Discovery project and GENESIS BSC0121 project.
