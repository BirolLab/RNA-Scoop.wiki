<p align="center">
  <kbd>
    <img src="https://github.com/msteph11/RNA-Scoop-Wiki-Images/blob/master/tsne.gif?raw=true" width="837" height="595"/>
  </kbd>
</p>
<p align="center">
  <em>Selecting groups of cells in the t-SNE plot and viewing differences in expression</em>
</p>

The t-SNE plot is generated from the loaded matrix files. To draw the t-SNE plot, press the "Draw t-SNE" button.

The t-SNE plot is interactive, allowing users to zoom in/out of different areas and pan the plot freely. To zoom into an area, put your mouse over that area and scroll towards yourself. Similarly to zoom out, scroll away from yourself. To pan the plot, hold down the control key and click and drag the cursor.

Cells are selectable via lasso selection. To select a group of cells, click and drag your cursor to create a lasso selection shape. After releasing the cursor, all cells that were in that shape will be selected. To select additional cells, hold down shift when you click and drag the mouse. When cells are selected, the isoforms in the isoform view are calculated based on their average expression in the selected cells only, and the dot plot is generated from the selected cells only as well. For more information on this, see the **Isoform view** section.

The t-SNE plot supports multiple label sets. See the **Label set manager** section for details.