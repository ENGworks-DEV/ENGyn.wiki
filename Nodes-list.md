This is a brief descriptions of the default Navisworks nodes included on each category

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

 