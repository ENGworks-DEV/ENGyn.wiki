This is a brief description of the default Navisworks nodes included on each category

## API
**API** nodes provide access to properties inherent to Navisworks and generic classes. They can be used to enhance accessibility to information.

***

### GetAPIParameters
Return list of parameters in element class. It can be used as a guide to query parameters values.

![](assets/API-GetAPIParameters.png)


### GetAPIPropertyValue
Returns value of class property

![](assets/API-GetAPIPropertyValue.png)

***
## Appearance
As the appearance profiler in Navisworks is not accesible by the API, you could recreate some of its features with the Appearance nodes.

### GetJsonProfileFromXML
Creates an Json version of the SearchSet sxml to be read by SetAppearanceByProfile

![](assets/Appearance-GetJsonProfileFromXML.png)


### SetAppearanceByProfile

Applies color and transparency to SearchSets settled in json profile

![](assets/Appearance-SetAppearanceByProfile.png)

### SetAppearanceBySelection
Applies color and transparency to selection

![](assets/Appearance-SetAppearanceBySelection.png)

***
## Clash
Clash nodes allows you to access and work with Clash Detective functionality. You can group, rename or query Clash Test, Clash groups and individual clashes.


### ASDKGroupByCluster 
 Group clashes in clash test by cluster. From ASDK SDK examples.

![](assets/Clash-ASDKGroupByCluster.png)

### ASDKGroupByGridIntersection

Group clashes in clash test by nearest grid intersection. From ASDK SDK examples. This node will not work if current document has no Grids.

![](assets/Clash-ASDKGroupByGridIntersection.png)

### ASDKGroupByLevel
Group clashes in clash test by nearest level. From ASDK SDK examples. This node will not work if current document has no levels.

![](assets/Clash-ASDKGroupByLevel.png)

### ASDKGroupByModel
Group clashes in clash test by Model. Input Model is a model in current document. From ASDK SDK examples.

![](assets/Clash-ASDKGroupByModel.png)

### BIM42Group
Port of awesome BIM42 addin, this node group clashes in by Level, Grid, Selection, Assignation, Approval or Status. This nodes can group clashes twice. It has everything built-in as dropdown boxes.

![](assets/Clash-BIM42Group.png)

###  CompactAllTests
Compact all clashes, run it disconnected or put any input to order the execution after any other node.

![](assets/Clash-CompactAllTests.png)

### GetClashInfo
Reports all relevant information (ok, maybe to much) from Clash result (group or single). Works great to export a report of clashes or to use it with RenameClash node. Needs to be connected to GetClashResults.

![](assets/Clash-GetClashInfo.png)

### GetClashResults
Return result of clashes from clash test. 

![](assets/Clash-GetClashResults.png)

### GetClashTest
Return clash tests in current document

![](assets/Clash-GetClashTest.png)

### GetElementsInClash
Return list elements involved on each clash result (group or single clash).

![](assets/Clash-GetElementsInClash.png)

### RefreshAllClashTests
Refresh all clashes in current document

![](assets/Clash-RefreshAllClashTests.png)

### RenameClashesByGuid
Rename a clash result by GUID. It's a good idea to use in excel/CSV after exporting the info with GetClashInfo's Clash Name and GUID 
![](assets/Clash-RenameClashesByGuid.png)

***
## Comments
### GetComment
Gets Comments list associated with SavedItem: e.g. Clash or Viewpoint
![](assets/Comment-GetComment.png)
***
## Excel
### FileWorkSheets
Get all the worksheets as a list of strings

![](assets/Excel-FileWorkSheets.png)
### ReadFromFile
Read Excel data. The node takes all used cells in the spreadsheet from the first worksheet available

![](assets/Excel-ReadFromFile.png)
### WriteToFile
Write Excel data. The node takes a List<string> and writes each element in a different cell

![](assets/Excel-WriteToFile.png)
***
## Input

### DoubleSlider
Slider of doubles with range and steps. Original VPLControl node

![](assets/Input-DoubleSlider.png)
### FilePathNode
File path dialog. Original VPLControl node

![](assets/Input-FilePathNode.png)
### IntegerSlider
Slider of integers with range and steps. Original VPLControl node

![](assets/Input-IntegerSlider.png)
### ExportAsCSV
Export input list content as string to CSV file

![](assets/Input-ExportAsCSV.png)
### ReadCSV
Read content of file and format as CSV input

![](assets/Input-ReadCSV.png)
### ReadTextFileNode
Read text from file. Input is a path.

![](assets/Input-ReadTextFileNode.png)
### SaveFile
Save file dialog. Select where to save a file
![](assets/Input-SaveFile.png)
### WriteTextToPath
Write text to file

![](assets/Input-WriteTextToPath.png)