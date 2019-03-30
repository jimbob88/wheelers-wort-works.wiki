# A Page Dedicated to Frequently Asked Questions

## Configuration Files

##### What are the Configuration Files?
The files `grain_data.txt`, `hop_data.txt`, `yeast_data.txt`, `water_chem_data.txt` and `defaults.txt` are your Configuration Files . The files `grain_data.txt` and `hop_data.txt` follow a replicated format of the configuration files found in Graham Wheeler's Beer Engine. 

##### What format do the Configuration Files use?
`grain_data.txt:`
```
[Grist Name]    [EBC]    [Type]    [Extract]    [Moisture]    [Fermentability]    [Single Line Description]
```
`hop_data.txt:`
```
[Hop Name]     [Type]    [Origin]    [Alpha]    [Use]    [Single Line Description]
```
`yeast_data.txt:`
```
[Yeast Name]    [Lab]    [Flocculation]    [Attenuation]    [Temperature]    [Origin]    [Single Line Description]
```
`water_chem_data.txt:`
```
[Addition Name]    [Time or N/A]    [Type]
```
`defaults.txt:`
```
efficiency=Efficiency Percentage
volume=Default Volume
evaporation=Scale from Volume to Boil Volume
LGratio=Liquor To Grist Ratio
attenuation=Default Attenuation
save_close=Save on Close
boil_time=Default Boil Time
replace_defaults=Wipe Default Database on Launch
```


##### Editing Configuration Files
When editing Configuration Files you have two main options. Firstly, to open Wheelers Wort Works and edit the values based off there retrospective editor (`hop_data.txt:Hop Editor`, `grain_data.txt:Grist Editor`, `yeast_data.txt:Yeast Editor`, `defaults.txt:Defaults Editor`). The other option is to open the retrospective text files and use the above formatting to input data. `hop_data.txt` and `grain_data.txt` can be overwritten by Graham Wheeler's Beer Engine Configuration Files if you wish to use an old database.

**Import Note when Editing Configuration Files:** By default, when you make changes to Database Files they merely append to/change the default values found inside `brew_data.py` and `brew_data2.py`. If you wish to overwrite the database (use only Configuration Files), you must uncheck the button `Update Default Configuration` or change `replace_defaults` under `defaults.txt` to True.
