## Input file formats
The input for RNA-Scoop consists of a single JSON file which specifies the paths to:

1. a GTF file containing the isoforms of interest 
2. a cell-by-isoform matrix file containing the expression level of these isoforms in each cell
3. a file containing labels for the columns of the matrix
4. a file containing labels for the rows of the matrix

### Matrix

In the matrix, every row represents a cell and each column represents an isoform. While it is expected that the values in the matrix will be in TPM, users can use any unit of transcript expression that they wish.

### Matrix Row Labels

The matrix row label file contains the labels that will be assigned to each cells on separate lines. For example, looking at the sample file above, we can see that the cell represented by the first row in the matrix will be assigned the label "".

### Matrix Column Labels

The matrix column label file contains the IDs of each of the isoform on separate lines. For example, looking at the sample file above, we can see that the ID of the isoform represented by the first column in the matrix is "".

**Note:** An isoform's ID in the GTF file must be the same as its ID in the matrix column label file. 

**Note:** The isoforms in the GTF and matrix do not have to be the same. For example, it is ok if an isoform is in the GTF file, but not the matrix. **RNA-Scoop will assume that that isoform is not expressed in the cells.**

********
## Loading a dataset
To load a dataset, type the JSON file's path into the field which reads "Insert path to file here". You can also drag and drop the JSON file into the field. This will automatically copy the path of the file into it. Once the path has been set, press "Enter" to load the dataset.

**Note:** The field which reads "Insert path to file here" must be in focus (surrounded by blue border) when "Enter" is pressed for the dataset to load.

## Gene selector dialogue

## Isoform view


### Isoform Representation

The isoform representation is similar to that used in UCSC Genome Browser and IGV. Exons are represented by boxes and lines represent spliced introns. By default, isoforms are drawn according to their exons' chromosomal coordinates as if the corresponding genes were on the positive strand of the genome. 

Isoforms are coloured according to their average expression in the cells in the t-SNE plot.

### Dot Plot

### Isoform View Settings

## TPM gradient

## Cell cluster view

## Label set manager

## Saving a session
blah