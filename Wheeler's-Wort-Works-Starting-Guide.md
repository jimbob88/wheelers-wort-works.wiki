This guide is not meant to be an all-inclusive guide for the usage of Wheeler's Wort Works but will cover the basics of what is to offer.

# The Recipe
### Banks' Hanson's Mild
Taken as an extract from Graham Wheeler's "Brew your own British Real Ale" Second Edition

| Fermentable Ingredient | 23 litres |   | Hop                  | 23 litres |
|------------------------|-----------|---|----------------------|-----------|
| Pale Malt (grams)      | 3190      |   | Fuggle Hops (grams)  | 21        |
| Crystal Malt (grams)   | 360       |   | Golding Hops (grams) | 18        |
| Black Malt (grams)     | 69        |   |                      |           |


# The Engine Room
On initial launch your Engine Room should look something like so:
![The Engine Room](https://user-images.githubusercontent.com/9913366/55430511-3c783400-5586-11e9-923e-f0ea010964e3.png)
### The Basics
We are first going to setup the name and the volume. To begin, click in the box with the text `No Name` (found in the top left corner), and press the backspace key to delete the contents. Now type the brew name - in this case `Banks' Hanson's Mild`. Now move your mouse right until you reach the Volume Entry (by default it contains the value 10.0) press in it and delete the number - replacing it with 23. Do the same with the following Boil Volume Entry (replacing the value with 23). **NOTE:** In Wheeler's Wort Works Volume is computed in Metric Litres.

Your window should now look something like this:

![Current Window](https://user-images.githubusercontent.com/9913366/55508028-e7edbb00-5650-11e9-83fe-030bdb0346e5.png)

### Adding Fermentable Ingredients (Grists)
Next we are going to want add the Fermentable Ingredients - otherwise known as grists. In Wheeler's Wort Works press the Add New button:

![Press the Add New button](https://user-images.githubusercontent.com/9913366/55508178-369b5500-5651-11e9-9cba-6141407d500b.png)

You should be greeted by the following dialogue:

![Add New Grist](https://user-images.githubusercontent.com/9913366/55431337-28cdcd00-5588-11e9-81af-24132acb122b.png)

Black Malt and Crystal Malt should be available towards the top of the screen, simply click each item then press `Add New` in the dialogue box - if Crystal Malt isn't visible scroll down slightly and you should see it. Pale Malt is not visible, you could choose to use the scroll-wheel or scroll-bar (to the right of the Listbox), but it is much easier to click in the Listbox and press `P`. You should now see Pale Malt as the second option available, click it then press Add New. You can now close this Dialogue.

Your Engine Room should now look something like this:

![Engine Room](https://user-images.githubusercontent.com/9913366/55508243-62b6d600-5651-11e9-8398-0e7359bd6b59.png)

Now we need to add weight to these items, you should see a small rectangle dedicated to buttons with different weights (masses) on them:

![The Add Weight Section](https://user-images.githubusercontent.com/9913366/55508401-bcb79b80-5651-11e9-9dea-12157c98becf.png)
  

In the Fermentable Ingredients (grists) area click on Pale Malt, then add 3190g to it. Do this by pressing `+1Kg` three times, then pressing `+100g` twice and finally pressing `-10g` once. Then press Crystal Malt and add 360g to it - do this by pressing `+100g` four times than `-10g` four times. Finally click Black Malt and add 69g.

Your Engine Room should now look like this:

![Current Window](https://user-images.githubusercontent.com/9913366/55508525-00120a00-5652-11e9-9b39-92619d33be95.png)

### Adding Hops
We will now move down the Engine Room to the area labelled `Hop Variety`. In Wheeler's Wort Works press the Add Hop button:
![Press the Add Hop button](https://user-images.githubusercontent.com/9913366/55508953-e45b3380-5652-11e9-86b9-efc74538f957.png)
 
You should be greeted by the following dialogue:

![Add New Hop](https://user-images.githubusercontent.com/9913366/55508944-e0c7ac80-5652-11e9-8cd0-79539c6ff324.png)

Like you did with the Grist menu add Fuggle and Golding by selecting from the menu (pressing `F` and `G` respectively when jumping quickly to that letter) and then pressing the Add New button in the dialogue.

Your Engine Room should now look something like this:

![Window+Hops](https://user-images.githubusercontent.com/9913366/55509668-626c0a00-5654-11e9-8bd0-7393fc07e2e2.png)

Now we need to add weight to these items, you should see a small rectangle dedicated to buttons with different weights (masses) on them:

![The Add Weight Section](https://user-images.githubusercontent.com/9913366/55509744-90e9e500-5654-11e9-9a66-37aab8873b39.png)

In the Hop Variety Area click on Fuggle, then move over to the `Adjust Weight` section and add 21g - do this by pressing `+10g` twice and `+1g` once. Then click Golding and add 18g - do this by pressing `10g` twice and `-1g` twice.

Your Engine Room should now look something like this:

![Engine Room](https://user-images.githubusercontent.com/9913366/55509948-166d9500-5655-11e9-8d64-77f8d9d14b7b.png)

# Saving the recipe
Now we have completed the creation of Banks' Hanson's Mild, you most likely would like to save your creation so you can come back to it at a later date. In the latest edition of Wheeler's Wort Works there are two types of save file, those being `·berf` and `.berfx`. More in-depth information can be discovered [here](https://github.com/jimbob88/wheelers-wort-works/wiki/File-Types-in-Wheeler's-Wort-Works), but this guide will only cover the basic concepts of both files (ripped from the aforementioned link).

## The `.berf` format
### The Basics
The first of Wheeler's Wort Works core save files is the `.berf` format. It is inherited from Graham Wheeler's Original Beer Engine. They have been implemented into Wheeler's Wort Works to provide loose backwards compatibility with the Original Beer Engine.

Wheeler's Wort Works' implementation of the `.berf` format allows the opening of old files and also allows a user to open Wheeler's Wort Works created `.berf` files in the Original Beer Engine (theoretically). **NOTE:** Properties such as Water Chemistry Additions and Yeasts are not compatible with the Original Beer Engine.

## The `.berfx` format
### The Basics
Wheeler's Wort Works incorporates an alternative saving system that is missing from Graham Wheeler's Beer Engine (this results in a loss in compatibility between the Original Beer Engine and Wheeler's Wort Works when using it). It's sole intent is to prevent the following occurrence/theoretical story:
***
It has been a grueling day of work, and a home brewer finally sits at his computer ready to set up for his next brew he is hoping to make at the week-end. He then discovers his current Belgian Pale Malt doesn't conform with his Baird Low Colour Pale Malt that was his normal Pale Malt. He decides to temporarily change his Pale Malt data to the values of his Belgian Pale Malt. After finishing he chooses to save the file as a `.berf` and walks away all his numbers exactly how he both expected and wanted.

A month goes past and he comes back to his Brew; however, on opening it he discovers all his numbers have deviated from what he had originally. He rushes to the Grist Editor and suddenly realizes he has reset his Pale Malt back to the Baird Low Colour Pale Malt values. He now has a file which looks different whenever he checks it, it deviates on any update of his database. A single change of a database value could provide drastically different results.

Here arrives the convenience of `.berfx`. He could simply have saved the file as a `.berfx` and it doesn't change when being opened, it works on anybodies' system even if they lack any database values.
***

## Saving these formats
Generally speaking the user goes to `File > Save` (Or press Ctrl+S) if they wish to save and overwrite their existing project, by default if the user hasn't saved their existing project yet the `Save As` menu will appear. Otherwise they should go to `File > Save As` (Or press Ctrl+Shift+S), which will open a dialogue in which they can choose the name and location of the save file as shown in the following GIF:
![Save As Dialogue](https://user-images.githubusercontent.com/9913366/55667821-50a78400-5859-11e9-8ba1-d5f0d06b0e61.gif)

The Save As Dialogue explained (LINUX):
![Save As Dialogue Explained](https://user-images.githubusercontent.com/9913366/55667982-3078c480-585b-11e9-9abd-dd5eff2c3fe2.png)

If you wish to save as a `.berfx` simply add `.berfx` to the end of your filename.

# Printing to the browser (HTML)
## The `.html` files
### The Simple HTML Option
To print a Simple HTML File simply go through the menus `File > Print > Simple HTML` or press `Ctrl+P`.
The idea of the HTML Option is a sharable document anybody can open, and also an easy to read record of your project. It may also be used as a quick reference point while brewing.

Banks' Hanson's Mild looks like this in Simple HTML Form:
![Banks' Hanson's Mild Simple HTML](https://user-images.githubusercontent.com/9913366/55668086-7c783900-585c-11e9-9bcf-80c81ef7fc5c.png)

### The Complex HTML Option 
To print a Complex HTML File simply go through the menus `File > Print > Complex HTML` or press `Ctrl+Shift+P`.
The Complex HTML File requires an internet connection; however, adds the ability to press on headers and sort by on each section.

Banks' Hanson's Mild works like this in Complex HTML Form:
![Banks' Hanson's Mild Complex HTML](https://user-images.githubusercontent.com/9913366/55668119-f5779080-585c-11e9-83ec-ef7eb5f6fccd.gif)