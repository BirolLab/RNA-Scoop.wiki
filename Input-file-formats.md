The input for RNA-Scoop consists of a single JSON file which specifies the paths to:

1. a GTF file containing the isoforms of interest 
2. a cell-by-isoform matrix file containing the expression level of these isoforms in each cell
3. a file containing labels for the columns of the matrix
4. a file containing labels for the rows of the matrix

### Matrix

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/v42FMt4/matrix.png" width="494" height="292"/>
  </kbd>
</p>

In the matrix, every row represents a cell and each column represents an isoform. While it is expected that the values in the matrix will be in TPM, users can use any unit of transcript expression that they wish.

### Matrix Row Labels

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/P4VLsN7/row.png" width="325" height="361"/>
  </kbd>
</p>

The matrix row label file contains the labels that will be assigned to each cells on separate lines. For example, looking at the sample file above, we can see that the cell represented by the first row in the matrix will be assigned the label "Microglia".

### Matrix Column Labels

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/48r8TDZ/column.png" width="325" height="361"/>
  </kbd>
</p>

The matrix column label file contains the IDs of each of the isoform on separate lines. For example, looking at the sample file above, we can see that the ID of the isoform represented by the first column in the matrix is "ENSMUST00000189941".

**Note:** An isoform's ID in the GTF file must be the same as its ID in the matrix column label file. 

**Note:** The isoforms in the GTF and matrix do not have to be the same. For example, it is ok if an isoform is in the GTF file, but not the matrix. **RNA-Scoop will assume that that isoform is not expressed in the cells.**