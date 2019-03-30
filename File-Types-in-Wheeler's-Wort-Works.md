Before this guide begins it is important to note when you see ~4 spaces then that should be a tab (`\t`) to prevent issues found later down the line.
***

# The `.berf` format
### The Basics
The first of Wheeler's Wort Works core save files is the `.berf` format. It is inherited from Graham Wheeler's Original Beer Engine. They have been implemented into Wheeler's Wort Works to provide loose backwards compatibility with the Original Beer Engine.

Wheeler's Wort Works' implementation of the `.berf` format allows the opening of old files and also allows a user to open Wheeler's Wort Works created `.berf` files in the Original Beer Engine. **NOTE:** Properties such as Water Chemistry Additions and Yeasts are not compatible with the Original Beer Engine.

### Further Information
The `.berf` format use Latin encoding - specifically `'ISO-8859-1'`- it is required to open the files. Some text editors may encounter issues when saving/opening this encoding. It is required as the save format due to it being the default and only accepted format for Graham Wheeler's Beer Engine and also seems to help with Graham's use of the symbol `\xa7` otherwise known as`§` to split sections.

### File Layout/Format
As mentioned in the previous section you must be using `'ISO-8859-1'` as the encoding for this file or it will not be accepted/will not work in the intended way.

##### At the top of file there should be all your ingredients laid out in the following fashion:
`Grists (Grains):`
```
grain§[Grist Name]    [EBC]    [Type]    [Units]    [Moisture]    [Fermentability]    [Mass in grams]    [Percentage]
```
---
`Hops:`
```
hop§[Hop Name]    [Type]    [Alpha]    [IBU/EBU]    [Grams]    [Time]    [Percentage] 
```
---
`Yeasts/Water Chemistry Additions (WWW Only):`
```
add§[Name]    [Dictionary of data]
```
Or
```
add§[Yeast Name]    {'Type': '[Generally D or L]', 'Lab': [Yeast Lab], 'Flocculation': '[Flocculation]', 'Attenuation': '[Attenuation]', 'Temperature': '[Temperature (found in form 19-22°)]', 'Description': '[A Single Line Description of the Yeast]', 'Origin': '[Origin]'}
```
Or
```
add§[Hop Like Water Chemistry Addition]	{'Values': {'Type': 'Hop', 'Time': [Time]}}
add§[Malt Like Water Chemistry Addition]    {'Values': {'Type': 'Malt'}}
```
---
##### Then you should have the brew data
```
default§efficiency	[Brew Efficiency in Percentage (i.e. 75)]
default§volume	[Brew Volume (Litres)]
miscel§recipename	[Brew Name]
miscel§ogfixed	[Is Original Gravity Fixed (1 or 0)]
miscel§ebufixed	[Are the IBU/EBUs Fixed (1 or 0)]
miscel§origgrav	[Brew Original Gravity]
```

