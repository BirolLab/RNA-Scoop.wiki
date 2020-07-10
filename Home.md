## Input file formats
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

********
## Loading a dataset
To load a dataset, type the JSON file's path into the field which reads "Insert path to file here". You can also drag and drop the JSON file into the field. This will automatically copy the path of the file into it. Once the path has been set, press "Enter" to load the dataset.

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/Y82vPdR/1.gif" width="839" height="581"/>
  </kbd>
</p>
<p align="center">
<em>Loading a dataset by dragging and dropping the JSON file</em>
</p>

<br/>

**Note:** The field which reads "Insert path to file here" must be in focus (surrounded by blue border) when "Enter" is pressed for the dataset to load.

## Gene selector dialogue

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/JzhN1NS/geneselector.png" width="622" height="382"/>
  </kbd>
</p>

The gene selector dialogue allows users to select genes for the isoform view, where all isoforms of selected genes are displayed. To open the dialogue, click on the "Select genes" button.

You can search for a gene of interest by typing its name or ID into the search box at the top. The "Genes" table is also sortable by ID, name, number of isoforms, and maximum fold change across clusters in the t-SNE plot. To sort the table, click on the column headers. Clicking on a header once will sort the table based on the values in that column in increasing order, and clicking on the header twice will sort the table based on the values in that column in decreasing order.

To select genes of interest, click on the gene in the "Genes" table and press the "Add selected" button. To remove a gene, click on the gene in the "Genes Shown" table and press the "Remove selected" button. To clear all selected genes, press the "Clear all" button. Note that you can select multiple genes at the same time by holding down the shift or control keys.

<p align="center">
  <kbd>
    <img src="https://github.com/msteph11/RNA-Scoop-Wiki-Images/blob/master/shortgeneselector.gif?raw=true" width="857" height="593"/>
  </kbd>
</p>
<p align="center">
  <em>Adding differentially expressed genes using the gene selector</em>
</p>


**Note:** The maximum fold change of a gene across the clusters in the t-SNE plot is the maximum of its isoforms' maximum fold changes. For example, consider a t-SNE plot where cells are either labelled "Th", "CTL" or "Treg". Consider a gene which has 2 isoforms: IsoformA and IsoformB. IsoformA has an average expression of 200 TPM in Th cells, 400 TPM in CTLs, and 800 TPM in Tregs. Its max fold change is then 4. IsoformB has an average expression of 100 TPM in Th Cells, 100 TPM in CTLs, and 800 TPM in Tregs. Its max fold change is 8. Since 8 > 4, the maximum fold change of the gene is 8.

## Isoform view 

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/9GLyZQR/isoformplot.png" width="932" height="647"/>
  </kbd>
</p>

### Isoforms

Isoform representation is similar to that used in UCSC Genome Browser and IGV. Exons are represented by boxes and lines represent spliced introns. By default, isoforms are drawn according to their exons' chromosomal coordinates as if the corresponding genes were on the positive strand of the genome. 

Isoforms are coloured according to their average expression in the cells in the t-SNE plot. When cells in the t-SNE plot are selected, the isoforms are coloured according to their average expression in the selected cells only. If the t-SNE plot has not been drawn yet, the isoforms are coloured gray. To find the actual average expression of an isoform, hover the cursor over it, and tooltip will appear with the value rounded to one decimal place.

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/sJYTkJx/statichover.png" width="468" height="246"/>
  </kbd>
</p>

Isoforms are selectable. When a group of isoforms is selected, the cells in the t-SNE plot which express any of those isoforms are selected. To select a group of isoforms, click and drag the mouse to create a rectangular selection box. When the mouse is released, all isoforms that were inside the box will be selected. To add to the group of selected isoforms, hold down shift when releasing the mouse. To remove isoforms from the selected group, hold down control when releasing the mouse.

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/KXCXPVF/select.gif" width="836" height="579">
  </kbd>
</p>
<p align="center">
  <em>Selecting a group of isoforms in the isoform view</em>
</p>

### Dot Plot

By default, a dot plot is drawn next to each isoform (if the t-SNE plot is drawn). Each dot is coloured according to its isoform's average expression in the cells of its cluster, and it's size represents the percentage of cells in its cluster which express the isoform. There are 4 dot sizes, the smallest is used if <= 25% of the cells in the cluster express the isoform, the second smallest if <= 50%, the third if <= 75% and the biggest if <= 100%.

If you hover your mouse over a dot, a tooltip displaying the average expression in the cluster and percentage of cells in the cluster which express the isoform will appear.

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/j4wPTx5/dothover.png" width="472" height="277"/>
  </kbd>
</p>

When cells are selected, the values in the dot plot are calculated based on the selected cells only.

### View Settings

<img align="right" src="https://i.ibb.co/qry6HHH/Annotation-2020-07-10-013607.png" width="365" height="305"/>
Users can change the settings of the isoform view by going to the Isoform plot sub-menu under the View menu. Users have the options:
* Reverse complement isoforms on the negative strand
  * Useful for datasets produced by strand specific sequencing
* Hide single-exon isoforms
  * Helps users hide potentially incomplete isoforms and noise from sequencing
* Hide the dot plot
* Display isoform and gene names/IDs
  * Gene labels can consist of gene IDs, gene names, or both. 
  * Isoforms have the option to be label-less, or be labelled with their isoform ID, isoform name, or both.
  
&nbsp;     
**Note:** If you choose to show gene name, and there is no name for one of the genes being displayed, it will be labelled with its ID instead. Similarly, if you choose to show isoform name, and one of the isoform's doesn't have a name, the isoform will either not be labelled, or be labelled with just its ID if that option is also selected.

<br/>

## TPM gradient

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/nDS5TsS/Annotation-2020-07-09-001204.png" width="598" height="277"/>
  </kbd>
</p>

The TPM gradient is the gradient by which the isoforms and dots in the dot plot are coloured. You can open the dialogue by pressing the "Set TPM gradient" button. 

In the dialogue you can change the TPM cut-offs, change the colors of the gradient, and change the scale of the gradient from linear to logarithmic, and vice versa. By default the TPM cut-offs are set to the automatic values, which are calculated based on the interquartile range of the non-zero matrix values.

**Note:** Specifically, the automatic max and min values are calculated as so:
 
IQR = Q3 - Q1 (based on non-zero values in matrix only)     
min = Q1 − 1.5 · IQR  
max = Q3 + 1.5 · IQR

## t-SNE Plot

<p align="center">
  <kbd>
    <img src="https://github.com/msteph11/RNA-Scoop-Wiki-Images/blob/master/tsne.gif?raw=true" width="837" height="595"/>
  </kbd>
</p>
<p align="center">
  <em>Selecting groups of cells in the t-SNE plot and viewing differences in expression</em>
</p>

The t-SNE plot is generated from the loaded matrix files. To draw the t-SNE plot, press the "Draw t-SNE" button.

The t-SNE plot is interactive, allowing users to zoom in/out of different areas and pan the plot freely. To zoom into an area, put your mouse over that area and scroll towards you. Similarly to zoom out, scroll away from you. To pan the plot, hold down the control key and click and drag the cursor.

Cells are selectable via lasso selection. To select a group of cells, click and drag your cursor to create a lasso selection shape. After releasing the cursor, all cells that were in that shape will be selected. To select additional cells, hold down shift when you click and drag the mouse. When cells are selected, the isoforms in the isoform view are calculated based on their average expression in the selected cells only, and the dot plot is generated from the selected cells only as well. For more information on this, see the **Isoform view** section.

The t-SNE plot supports multiple label sets. See the **Label set manager** section for details.

## Label set manager

<p align="center">
  <kbd>
    <img src="https://i.ibb.co/cF4SqKD/labelset.png" width="495" height="358"/>
  </kbd>
</p>

The label set manager allows users to switch between label sets and create new label sets via cell selection. To open the label set manager dialogue, press the "Change cluster labels" button.

To change the label set in use, click on the desired label set in the list. To remove a label set, click on it and then press the "Remove selected" button.

To add a new label set, press the "Add new" button. You will then be able to customize your new label set. 

To add a custom label and color to a group of cells, select those cells in the t-SNE plot (see the **t-SNE plot** section for instructions on how to do this) and then press the button labelled "Add new cluster from cell selection". To change the label text, double click on the label in the cluster labels table. Type your preferred label into the text box and then press "Enter". To change the color, use the custom color picker in the color column.

To remove a cluster label from the label set, select the cluster label in the table, and then press the "Remove selected" button.

To change the name of the label set, type the desired name into the text box at the top.

Save the label set by pressing the "Save label set" button. Once the label set is saved, you will be able to use it at any time during the session.

## Saving, loading and resetting a session

### Saving a session
**You can save your the settings of RNA-Scoop (isoform view settings, which panels are open/closed, path to last loaded JSON file, console messages)** to a JSON file and load it at any time. To save a session, click on the "Save session" option in the File menu. You will then be able to give your JSON file a name, and choose the location to save it.

**Note:** Each time you close RNA-Scoop your current settings are automatically saved to JSON file (in a directory named .rnascoop). When you open the program again, these settings will be loaded.

### Loading a session
To load a session, go under the File menu and click the "Load session" option. Use the file chooser to navigate to a previously saved JSON file, and select it to load it.

**Note:** When loading a new session, all data from current session (matrix, GTF file, console messages...) is cleared.

### Resetting a session
Resetting a session clears all current session data (matrix, GTF file, console messages, path to JSON file), and sets the settings of RNA-Scoop to the default. To reset a session, go under the File menu and press the "Reset session" option.

