## Input file formats
The input for RNA-Scoop consists of a single JSON file which specifies the paths to:

1. a GTF file containing the isoforms of interest 
2. a cell-by-isoform matrix file containing the expression level of these isoforms in each cell
3. a file containing labels for the columns of the matrix
4. a file containing labels for the rows of the matrix

### Matrix

In the matrix, every row represents a cell and each column represents an isoform. While it is expected that the values in the matrix will be in TPM, users can use any unit of transcript expression that they wish.

### Matrix Row Labels

### Matrix Column Labels
 
********
## Loading a dataset
To load a dataset, type the JSON file's path into the field which reads "Insert path to file here". You can also drag and drop the JSON file into the field. This will automatically copy the path of the file into it. Once the path has been set, press "Enter" to load the dataset.

**Note:** The field which reads "Insert path to file here" must be in focus (surrounded by blue border) when "Enter" is pressed for the dataset to load.

## Isoform view

**Isoform Representation**

**Dot Plot**

**Isoform View Settings**

## Cell cluster view

## Saving a session
blah