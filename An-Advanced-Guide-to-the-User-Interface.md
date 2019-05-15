This is a work-in-progress guide to the Engine Room (hence it not being included in the table of contents)

# The Engine Room

This guide is intended to clear up obscurity surrounding the use of, and the different buttons (special thanks to Bobbicat once again for providing some simple starting ways to write this section of the wiki).

## Brew Properties
This section refers to options surrounding options to do with the setup of a brew (not including settings found in the `Defaults Editor`).

These settings are found at the top of the Engine Room:

![Brew Properties](https://user-images.githubusercontent.com/9913366/56062043-14958700-5d63-11e9-9e0b-37af6d242ded.png)

### Recipe Name
The first setting you come across in this section is `Recipe Name`, and it is as simple as it sounds it is the name of your brew.

### Volume
Moving left you find a smaller entry labelled `Volume:` and it is the volume of your brew in Litres (US Liters) and is used for many of the calculations (all volume-involving calculations bar those stated in [The Boil Volume Section]()). 

### Boil Volume
The last item in this section is the entry labelled `Boil Volume:` you will have seen it change when you changed the volume entry - by default it sets itself to 110% of Volume - and it is used for the following calculations (as a replacement for volume):

Boil Gravity -> `boil_grav()` so therefore used to calculate the Utilization of hops.

Total IBUs -> `refresh_ibu()`

Individual Hop IBUs -> `refresh_indiv_ibu()`

If you do not understand the use of Boil Volume, it would be recommended to set it to the same as Volume. (The concept of Boil Volume will be further expanded in the future)

## Fermentable Ingredients (Grains/Grists)

Underneath the Brew Properties section is where users will find the Fermentable Ingredients Section:

![Fermentable Ingredients](https://user-images.githubusercontent.com/9913366/56062655-0d6f7880-5d65-11e9-85f6-4708a2377c4d.png)
(Will be Expanded in the Future)
***
### Fermentable Ingredients Table
The first section of the Fermentable Ingredients area you discover is the table in which items are placed:

![Fermentable Ingredients Table](https://user-images.githubusercontent.com/9913366/56091443-f638a400-5ea6-11e9-9b15-d511d377648a.png)

This table is where you will be able to see your current Grists.

#### The Columns
##### `Fermentable Ingredient`
This column contains the name of the ingredient i.e. Amber Malt

##### `EBC`
EBC stands for European Brewing Convention, the lower this number is the lighter the malt is. 

- `6 - 9` EBC: Pale to light blonde
- `9 - 12` EBC: Blonde - yellow
- `12 - 20` EBC: Gold
- `20 - 30` EBC: Amber
- `30 - 45` EBC: Copper
- `45 - 75` EBC: Dark copper / brown
- `75 - 120` EBC: Very dark brown, transparent
- `>120` EBC: Black, non transparent

Source: https://www.beerwulf.com/en-nl/articles-about-craft-beer/beer-and-figures

##### `Grav`
Short for Gravity, this shows the amount of gravity the Grist has. So if you have a beer of original gravity `1031.9`, all the numbers in the Grav column should sum to `~31.9`

##### `lb:oz`
Simply put, this is the weight put in the format `pounds:ounces` (it is NOT a ratio).

##### `Grams`
The mass of the given Grist in grams.

##### `%`
The percentage of mass the given Grist has. For example, if you have two grists with `100g` and `200g` respectively the first would have `33.3%` and the second would have `66.6%`.
***
### Add New button
The `Add New` button is rather self explanatory it is used to add new Grists to the Fermentable Grists Table.

![Add New Screenshot](https://user-images.githubusercontent.com/9913366/56091857-161e9680-5eac-11e9-9ae2-4047aafbca26.png)

#### The Dialogue
![Add New Dialogue](https://user-images.githubusercontent.com/9913366/56091710-0e5df280-5eaa-11e9-8068-023c14637af2.png)

This Dialogue is also rather self-explanatory - clicking on items in the table than pressing Add New will add the item into your Fermentable Ingredients Table. 

This is show in this short clip:

![Short Add New Clip](https://user-images.githubusercontent.com/9913366/56091838-deafea00-5eab-11e9-94aa-fd21d0fa36c9.gif)

### Adjust Weight

The Adjust Weight Section (Found just underneath the Add New button), is where you can adjust the MASS of the selected Grist.

![Adjust Weight](https://user-images.githubusercontent.com/9913366/56091911-f176ee80-5eac-11e9-9a9b-64e05ec4b4d3.png)

This short clip outlines its usage:
![Adjust Weight Clip](https://user-images.githubusercontent.com/9913366/56091924-2aaf5e80-5ead-11e9-9e3d-9f023ec74124.gif)

#### Using Imperial Units
If you wish to use Imperial Units (i.e. lb/oz) you must check the Imperial Units Button:

![Imperial Units](https://user-images.githubusercontent.com/9913366/56091954-b0330e80-5ead-11e9-9d25-86d009cfb74d.gif)

#### Remove
If you wish to remove an inputted item, you use simple select the grain that you wish to remove, then press the button labelled `Remove`. This clip outlines its usage:

![Remove Button](https://user-images.githubusercontent.com/9913366/56417060-a7b24d80-628a-11e9-8015-1803d26c2d3e.gif)

#### Original Gravity
> Original Gravity (OG), sometimes called original extract, is a measure of the solids content originally in the wort, before alcoholic fermentation has commenced to produce the beer. OG is one of the major measurements used by brewers to determine the future alcohol content of a beer fermented from a particular wort. [Source](https://beerandbrewing.com/dictionary/c9EBwhgZpA/)

The number produced is in the 1000s yet many brewers use only 1s - it doesn't exactly matter but Wheeler's Wort Works requires you use numbers around the 1000s (not 1.x).