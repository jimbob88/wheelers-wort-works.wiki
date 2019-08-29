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

### The `Recalculate` Button
The Recalculate button is used to force an update of the calculations performed by Wheeler's Wort Works, often this recalculation is done automatically; however, the button is there as a just in case type system to help when using fixed settings.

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
Simply put, this is the mass put in the format `pounds:ounces` (it is NOT a ratio).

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

This is shown in this short clip:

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
If you wish to remove an inputted grist, you select the grain that you wish to remove, then press the button labelled `Remove`. This clip outlines its usage:

![Remove Button](https://user-images.githubusercontent.com/9913366/56417060-a7b24d80-628a-11e9-8015-1803d26c2d3e.gif)

#### Original Gravity
> Original Gravity (OG), sometimes called original extract, is a measure of the solids content originally in the wort, before alcoholic fermentation has commenced to produce the beer. OG is one of the major measurements used by brewers to determine the future alcohol content of a beer fermented from a particular wort. [Source](https://beerandbrewing.com/dictionary/c9EBwhgZpA/)

The number produced is in the 1000s yet many brewers use only 1s - it doesn't exactly matter but Wheeler's Wort Works requires you use numbers around the 1000s (not 1.x).

##### Fixed Original Gravity
Specified by the checkbutton found next to the Original Gravity Input Field:
![Fixed Original Gravity Checkbutton](https://user-images.githubusercontent.com/9913366/63685867-57c73280-c7f8-11e9-841d-026bd3e771ae.png)

Having the Fixed Original Gravity Checkbutton checked allows for the user to specify an Original Gravity and then lock this gravity into place. For example, checking this option when the Original Gravity is 1050 will keep the Original Gravity at ~1050. After having checked this option, the addition of mass is changed from specific values to percentages like so:
![Fixed Original Gravity Checkbutton Checked](https://user-images.githubusercontent.com/9913366/63686418-bd67ee80-c7f9-11e9-81eb-a500fdc6675c.png)

Currently there is an issue with this system surrounding rounding point errors within python, where if you have a grist at 100% then add a new one at 10%, you end up with the original 100% becoming 90.9% and the 10% becoming 9.1%, like so:

![Rounding Point Error](https://user-images.githubusercontent.com/9913366/63686752-9c53cd80-c7fa-11e9-8fbe-d08e067bd81e.png)


#### Zero
If you wish to reset an inputted grist, you select the grain that you wish to reset, then press the button labelled `Zero`. This clip outlines its usage:

![Zero Button](https://user-images.githubusercontent.com/9913366/63685626-c1930c80-c7f7-11e9-9aae-101e509a8e75.gif)

## The Hops Section
![The Hops Section](https://user-images.githubusercontent.com/9913366/63687092-8f83a980-c7fb-11e9-9f11-f8cb13ce0625.png)

### Hop Varieties Table
![Hop Varieties Table](https://user-images.githubusercontent.com/9913366/63688098-47b25180-c7fe-11e9-9e0e-55b82589c4ec.png)

#### The Columns
##### `Hop Variety`
This column contains the name of the hop i.e. Challenger

##### `Type`
Whether it is a Whole or Pellet Hop. [You can find out more about this topic here](https://www.northernbrewer.com/blogs/customize-your-brew/whole-vs-pellet-hops)

##### `Alpha`
This specifies the AAU (Alpha Acid Units) within a hop, these units show the potential bitterness of a hop. One ounce of hops with an alpha acid content of 1 percent contains 1 AAU. [Source](https://www.midwestsupplies.com/what-are-alpha-acid-aau-hbu-ibu)

##### `Time`
The amount of time the hops will be boiled for, where you place the hop in x amount of minutes before flame off.

##### `% Util`
The proportion of alpha acid that will remain in solution after the boil. Generally speaking, the longer the boil, the more Alpha Acid Utilization (although higher gravities will result in a lower amount of utilization)

##### `IBUs`
IBU stands for International Bitterness Units:
```
IBU    =    mass in grams x alpha acid x utilisation rate
	  -------------------------------------------------
			 Volume x 10
```

##### `lb:oz`
Simply put, this is the mass put in the format `pounds:ounces` (it is NOT a ratio).

##### `%`
The percentage of mass the given hop has. For example, if you have two hops with `100g` and `200g` respectively the first would have `33.3%` and the second would have `66.6%`.

***

### Add Hop button
The `Add Hop` button is rather self explanatory it is used to add new Hops to the Hop Variety Table.

#### The Dialogue
![Add Hop Dialogue](https://user-images.githubusercontent.com/9913366/63689367-aaf1b300-c801-11e9-99cf-09fcb0c2099a.png)

This Dialogue is also rather self-explanatory, it is split into two columns, the first being the Hop Variety and the second being the [Type](https://github.com/jimbob88/wheelers-wort-works/wiki/An-Advanced-Guide-to-the-Engine-Room#type) Clicking on items in the table than pressing Add New will add the item into your Hop Variety Table. 

This is shown in this short clip:
![Short Add Hop Clip](https://user-images.githubusercontent.com/9913366/63689785-cf9a5a80-c802-11e9-84bd-a4a6bd716c9d.gif)

### Adjust Weight

The Adjust Weight Section (Found just underneath the Add Hop button), is where you can adjust the MASS of the selected Hop.

![Adjust Weight](https://user-images.githubusercontent.com/9913366/63690066-a201e100-c803-11e9-8ca8-15d421666182.png)

This short clip outlines its usage:

![Adjust Weight Clip](https://user-images.githubusercontent.com/9913366/63691375-f064af00-c806-11e9-8c8f-c9f88e7a031e.gif)

#### Using Imperial Units
If you wish to use Imperial Units (i.e. lb/oz) you must check the Imperial Units Button:

![Peek 2019-08-26 13-47](https://user-images.githubusercontent.com/9913366/63692336-52beaf00-c809-11e9-8637-0f77cf56be28.gif)

#### Bitterness IBUs
> International Bitterness Units (IBU) is the standard measurement of perceived bitterness in beer, a quality imparted by the addition of hops during its brewing process. [Source](https://www.thespruceeats.com/international-bitterness-units-353089)

##### Fixed Bitterness IBUs 
The basic concept is found [here](https://github.com/jimbob88/wheelers-wort-works/wiki/An-Advanced-Guide-to-the-Engine-Room/_edit#fixed-original-gravity)

#### Zero
If you wish to reset an inputted hop, you select the hop that you wish to reset, then press the button labelled `Zero`. This clip outlines its usage:

![Hop Reset Example](https://user-images.githubusercontent.com/9913366/63697300-8eab4180-c814-11e9-8a41-cd039de30d08.gif)

#### Remove
If you wish to remove an inputted hoop, you select the hop that you wish to remove, then press the button labelled `Remove`. This clip outlines its usage:

![Remove Button](https://user-images.githubusercontent.com/9913366/63961979-e1416380-ca89-11e9-8b33-db77fdbe2bfb.gif)

#### Alpha Increase/Decrease
![Alpha Increase/Decrease Buttons](https://user-images.githubusercontent.com/9913366/63697996-dda5a680-c815-11e9-95b5-1b2766f1730d.png)
The use of these buttons allows a user to change the amount of [Alpha Acid](https://github.com/jimbob88/wheelers-wort-works/wiki/An-Advanced-Guide-to-the-Engine-Room#alpha) within the Hop.

#### Time Increase/Decrease
![2019-08-26_15-38](https://user-images.githubusercontent.com/9913366/63698836-9a4c3780-c817-11e9-99f5-cf0a2676689e.png)
The use of these buttons allows a user to change the amount in the [Time Column](https://github.com/jimbob88/wheelers-wort-works/wiki/An-Advanced-Guide-to-the-Engine-Room#time) of the selected Hop.

## The Quit Button
The Quit button does exactly what is says on the tin - it allows the user to quit Wheeler's Wort Works, it is no different from closing the program in any other way. 