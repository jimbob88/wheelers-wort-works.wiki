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

