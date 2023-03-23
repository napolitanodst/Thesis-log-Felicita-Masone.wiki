## Spatial transcriptome data from coronal mouse brain sections after striatal injection of heme and heme-hemopexin

The hemoglobin-derived secondary red blood cell toxin heme is believed to represent a key factor in the multifactorial pathophysiology of secondary brain injury after intracranial hemorrhage. This dataset provides spatially resolved information on the dose-dependent transcriptional changes in the mouse brain after exposure to heme with or without the heme-scavenger hemopexin.

This dataset consists of seven samples made from coronal sections of mouse brain:
1. control, no treatment
2. 0.30 nmol heme-albumin in 10 µL
3. 1.25 nmol heme-albumin in 10 µL
4. 5.0 nmol heme-albumin in 10 µL
5. 10 nmol heme-albumin in 10 µL
6. 10 nmol heme-hemopexin in 10 µL
7. 10 µL saline (sham)

***
For each sample we have the following files
* **_tissue_positions_list.csv_**, a text file containing the table with rows that correspond to spots and columns specifiying the barcode, the tissue state, the row and column coordinate in the array, and the row and column pixel coordinate in the histological image.

* **_aligned_fiducials.jpg_**, image with the overlay of the histological image and the fiducial spots found by the fiducial alignment algorithm.

* **_detected_tissue_image.jpg_**, image with the overlay of the histological image and all features, where the features under tissue found by the alignment algorithm are highted in red.

* _**scalefactors_json.json**_, scale factors for the alignement of the feature spots and the image of the histological section calculagted by the alignment algorithm.

* _**tissue_hires_image.png**_, image of the H&E stained histological section (high resolution)

* _**tissue_lowres_image.png**_, image of the H&E stained histological section (low resolution)

* **_matrix.mtx.gz_**, count expression matrix

* _**barcodes.tsv.gz**_ (List of all unique 10 x barcode with sample origin)

* **_features.tsv.gz_**, identifier and name of all features

* _**filtered_feature_bc_matrix.h5**_, feature-barcode matrix filtered for barcodes from spots under tissue, where each element of the matrix is the number of UMIs associated with a feature (row) and a barcode (column).

* _**cloupe.cloupe**_, proprietary file for visualization of the data in the Loupe browser from 10X genomics.

* _**metrics_summary.csv**_, table with the summary of the experiment

* _**anatomy.csv**_, file containing the anatomical region where each spot is located

* **_injection_site.csv_**, file that contains the coordinates of the injection site. Available only for samples "control," "heme_1000," and "sham"
***
* [Reference paper](https://www.sciencedirect.com/science/article/pii/S2352340922000786)
* Direct link to the [dataset](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE182127)
* [Zenodo](https://doi.org/10.5281/zenodo.5638720)