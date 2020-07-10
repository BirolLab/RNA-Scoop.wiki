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

Users can change the settings of the isoform view by going to the Isoform plot sub-menu under the View menu. Users have the option to:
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
