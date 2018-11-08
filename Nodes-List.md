This is a brief description of the default Navisworks nodes included on each category

## API
**API** nodes provide access to properties inherent to Navisworks and generic classes. They can be used to enhance accessibility to information.

***

### GetAPIParameters
Return list of parameters in element class. It can be used as a guide to query parameters values.

![](assets/Nodes/API-GetAPIParameters.png)


### GetAPIPropertyValue
Returns value of class property

![](assets/Nodes/API-GetAPIPropertyValue.png)

***
## Appearance
As the appearance profiler in Navisworks is not accesible by the API, you could recreate some of its features with the Appearance nodes.

### GetJsonProfileFromXML
Creates an Json version of the SearchSet sxml to be read by SetAppearanceByProfile

![](assets/Nodes/Appearance-GetJsonProfileFromXML.png)


### SetAppearanceByProfile

Applies color and transparency to SearchSets settled in json profile

![](assets/Nodes/Appearance-SetAppearanceByProfile.png)

### SetAppearanceBySelection
Applies color and transparency to selection

![](assets/Nodes/Appearance-SetAppearanceBySelection.png)

***
## Clash
Clash nodes allows you to access and work with Clash Detective functionality. You can group, rename or query Clash Test, Clash groups and individual clashes.


### ASDKGroupByCluster 
 Group clashes in clash test by cluster. From ASDK SDK examples.

![](assets/Nodes/Clash-ASDKGroupByCluster.png)

### ASDKGroupByGridIntersection

Group clashes in clash test by nearest grid intersection. From ASDK SDK examples. This node will not work if current document has no Grids.

![](assets/Nodes/Clash-ASDKGroupByGridIntersection.png)

### ASDKGroupByLevel
Group clashes in clash test by nearest level. From ASDK SDK examples. This node will not work if current document has no levels.

![](assets/Nodes/Clash-ASDKGroupByLevel.png)

### ASDKGroupByModel
Group clashes in clash test by Model. Input Model is a model in current document. From ASDK SDK examples.

![](assets/Nodes/Clash-ASDKGroupByModel.png)

### BIM42Group
Port of awesome BIM42 addin, this node group clashes in by Level, Grid, Selection, Assignation, Approval or Status. This nodes can group clashes twice. It has everything built-in as dropdown boxes.

![](assets/Nodes/Clash-BIM42Group.png)

###  CompactAllTests
Compact all clashes, run it disconnected or put any input to order the execution after any other node.

![](assets/Nodes/Clash-CompactAllTests.png)

### GetClashInfo
Reports all relevant information (ok, maybe to much) from Clash result (group or single). Works great to export a report of clashes or to use it with RenameClash node. Needs to be connected to GetClashResults.

![](assets/Nodes/Clash-GetClashInfo.png)

### GetClashResults
Return result of clashes from clash test. 

![](assets/Nodes/Clash-GetClashResults.png)

### GetClashTest
Return clash tests in current document

![](assets/Nodes/Clash-GetClashTest.png)

### GetElementsInClash
Return list elements involved on each clash result (group or single clash).

![](assets/Nodes/Clash-GetElementsInClash.png)

### RefreshAllClashTests
Refresh all clashes in current document

![](assets/Nodes/Clash-RefreshAllClashTests.png)

### RenameClashesByGuid
Rename a clash result by GUID. It's a good idea to use in excel/CSV after exporting the info with GetClashInfo's Clash Name and GUID
 
![](assets/Nodes/Clash-RenameClashesByGuid.png)

***
## Comments
### GetComment
Gets Comments list associated with SavedItem: e.g. Clash or Viewpoint

![](assets/Nodes/Comment-GetComment.png)
***
## Excel
### FileWorkSheets
Get all the worksheets as a list of strings

![](assets/Nodes/Excel-FileWorkSheets.png)

### ReadFromFile
Read Excel data. The node takes all used cells in the spreadsheet from the first worksheet available

![](assets/Nodes/Excel-ReadFromFile.png)

### WriteToFile
Write Excel data. The node takes a List<string> and writes each element in a different cell

![](assets/Nodes/Excel-WriteToFile.png)

***
## Input

### DoubleSlider
Slider of doubles with range and steps. Original VPLControl node

![](assets/Nodes/Input-DoubleSlider.png)

### FilePathNode
File path dialog. Original VPLControl node

![](assets/Nodes/Input-FilePathNode.png)

### IntegerSlider
Slider of integers with range and steps. Original VPLControl node

![](assets/Nodes/Input-IntegerSlider.png)

### ExportAsCSV
Export input list content as string to CSV file

![](assets/Nodes/Input-ExportAsCSV.png)

### ReadCSV
Read content of file and format as CSV input

![](assets/Nodes/Input-ReadCSV.png)

### ReadTextFileNode
Read text from file. Input is a path.

![](assets/Nodes/Input-ReadTextFileNode.png)

### SaveFile
Save file dialog. Select where to save a file

![](assets/Nodes/Input-SaveFile.png)

### WriteTextToPath
Write text to file

![](assets/Nodes/Input-WriteTextToPath.png)

***
## List
Nodes to works with lists.

### FilterMask
Filter a list by a boolean mask

![](assets/Nodes/List-FilterMask.png)

### GetItemAtIndex
Get item of list at an specific index

![](assets/Nodes/List-GetItemAtIndex.png)

### ListFlatten
Flatten a list by specific level

![](assets/Nodes/List-ListFlatten.png)

### ListTranspose
Transpose list of lists

![](assets/Nodes/List-ListTranspose.png)

***
## Navisworks
Nodes to work with general Navisworks objects, like documents.

### CurrentDocument
Get current Navisworks document

![](assets/Nodes/Navisworks-CurrentDocument.png)

### CurrentModelName
Get current document's name

![](assets/Nodes/Navisworks-CurrentModelName.png)

### GetValueByCatProp
Return value of ModelItem property by category (tab name) and property

![](assets/Nodes/Navisworks-GetValueByCatProp.png)

### ModelsInDocument
Get models appended to current document

![](assets/Nodes/Navisworks-ModelsInDocument.png)


### RefreshLinks
Refresh all links (NWC, NWD) in current document

![](assets/Nodes/Navisworks-RefreshLinks.png)

### SaveNWFile
Save current document as NWF or NWD depending on the extension used on the file path

![](assets/Nodes/Navisworks-SaveNWFile.png)

### SetValueByCatProp
Write properties to ModelItems into an UserTab. Category is the name of the UserTab

![](assets/Nodes/Navisworks-SetValueByCatProp.png)


***
## Selection
Nodes to works with selections and selected elements in Model.

### GetSearchSets
Return all SelectionSets and SearchSets available in current model. SearchSets can be filters using GetAPIParameterValue and quering HasSearch for true

![](assets/Nodes/Selection-GetSearchSets.png)

### GetElementFromSearch
Returns elements in SearchSet

![](assets/Nodes/Selection-GetElementFromSearch.png)

### GetCurrentSelection
Returns elements in current selection

![](assets/Nodes/Selection-GetCurrentSelection.png)

### CreateSearchSet
Create a SearchSet based on a simple search by Category, property and Value

![](assets/Nodes/Selection-CreateSearch.png)

### CreateSearch
Creates a simple search (conditions = value) to be used with "SetSearchRelation" and "CreateSearchSetFromSearch". All inputs are strings, Negate inverts the search .

![](assets/Nodes/Selection-CreateSearchSets.png)

### SetSearchRelation
Join two Searchs by concatenation (AND) or group (OR)

![](assets/Nodes/Selection-SetSearchRelation.png)

### CreateSearchSetsFromSearch
Creates a search set from a search

![](assets/Nodes/Selection-CreateSearchSetsFromSearch.png)

#### Example of use
Image below shows an example of search set creation from strings. **You can replace the string input with text from Excel/CSV.**

![](assets/Nodes/Selection-GetElementFromSearch-Example.png)


***
## String
Nodes to work with strings (text)

### StringToLower
Return string all in lower

![](assets/Nodes/String-StringToLower.png)

### StringToUpper
Return string in UPPER

![](assets/Nodes/String-StringToUpper.png)


### StringContains
Returns true if string contains specific substring

![](assets/Nodes/String-StringContains.png)

### StringReplace
Replace substring in string

![](assets/Nodes/String-StringReplace.png)


***
## Viewpoints
Nodes to work with viewpoints

### GetViewpoints
Return all viewpoints in current document

![](assets/Nodes/Viewpoints-GetViewpoints.png)


### RenameViewpoints
Rename viewpoint by name string

![](assets/Nodes/Viewpoints-RenameViewpoints.png)

### RenameViewpointsByGUID
Rename viewpoint by its GUID and new name as strgin. Great to use with a CSV list of GUIDs/Names

![](assets/Nodes/Viewpoints-RenameViewpointsByGUID.png)


### ExportViewpoint
Export viewpoint. Set file path, name and image widht and height

![](assets/Nodes/Viewpoints-ExportViewpoint.png)
