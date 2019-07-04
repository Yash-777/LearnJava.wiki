#### Generate A [List Of Sheet Names](https://www.howtoexcel.org/tips-and-tricks/how-to-generate-a-list-of-sheet-names-from-a-workbook-without-vba/) From A Workbook

| Create our named function | Formula |
| :-- | :-- |
| Go to the Formulas tab. Press the Define Name button. | In a sheet within the workbook enter the numbers 1,2,3,etc… into column A starting at row 2 and then in cell B2 enter the following formula and copy and paste it down the column until you have a list of all your sheet names. |
| `=REPLACE(GET.WORKBOOK(1),1,FIND("]",GET.WORKBOOK(1)),"")` | `=INDEX(SheetNames,A2)` |
| ![](https://cdn-5a6cb102f911c811e474f1cd.closte.com/wp-content/uploads/2016/12/Step-002-How-To-Generate-A-List-Of-Sheet-Names-From-A-Workbook-Without-VBA.png) | ![](https://cdn-5a6cb102f911c811e474f1cd.closte.com/wp-content/uploads/2016/12/Step-003-How-To-Generate-A-List-Of-Sheet-Names-From-A-Workbook-Without-VBA.png) |