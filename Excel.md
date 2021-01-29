#### [Format Painter](https://www.excel-easy.com/examples/format-painter.html)

The Format Painter copies formatting from one place and applies it to another.

| Steps | Image |
| :-- | :--: |
| 1. Select the cell.<br />2. Double-Click the Format Painter Icon. Note: This will keep the paint brush next to your cursor:<br />3. Click every cell you want to copy the format to.<br />4. When finished, click the Format Painter icon again or hit ESC to remove the paint brush from your cursor. | ![](https://www.excel-easy.com/examples/images/format-painter/click-format-painter.png) |

#### [Freeze panes to lock rows and columns](https://support.microsoft.com/en-us/office/freeze-panes-to-lock-rows-and-columns-dab2ffc9-020d-4026-8121-67dd25f2508f)

To keep an area of a worksheet visible while you scroll to another area of the worksheet, go to the View tab, where you can Freeze Panes to lock specific rows and columns in place, or you can Split panes to create separate windows of the same worksheet.

| Steps | Image |
| :-- | :--: |
| * Select the cell below the rows and to the right of the columns you want to keep visible when you scroll.<br />* Select `View > Freeze Panes > Freeze Panes`. | ![](https://support.content.office.net/en-us/media/f869675c-37c2-4140-9d9f-194478d3bd58.png) |


> [Filter for unique values or remove duplicate values](https://support.microsoft.com/en-us/office/filter-for-unique-values-or-remove-duplicate-values-ccf664b0-81d6-449b-bbe1-8daaec1e83c2)

----

#### Generate A [List Of Sheet Names](https://www.howtoexcel.org/tips-and-tricks/how-to-generate-a-list-of-sheet-names-from-a-workbook-without-vba/) From A Workbook

| Create our named function | Formula |
| :-- | :-- |
| Go to the Formulas tab. Press the Define Name button. | In a sheet within the workbook enter the numbers 1,2,3,etc… into column A starting at row 2 and then in cell B2 enter the following formula and copy and paste it down the column until you have a list of all your sheet names. |
| `=REPLACE(GET.WORKBOOK(1),1,FIND("]",GET.WORKBOOK(1)),"")` | `=INDEX(SheetNames,A2)` |
| ![](https://cdn-5a6cb102f911c811e474f1cd.closte.com/wp-content/uploads/2016/12/Step-002-How-To-Generate-A-List-Of-Sheet-Names-From-A-Workbook-Without-VBA.png) | ![](https://cdn-5a6cb102f911c811e474f1cd.closte.com/wp-content/uploads/2016/12/Step-003-How-To-Generate-A-List-Of-Sheet-Names-From-A-Workbook-Without-VBA.png) |