# Creating Stat Profiles
Stat Profiles can be created from the Create Asset menu in the Project window (Create > Stat Profiles).

A Stat Profile asset contains the stats for a single object. Multiple profiles can then be used to define different variations or difficulty settings for that object. 

***

# Opening the Stat Editor
After creating a Stat Profiles asset, you can open the Stat Editor in either of the following ways:

* Double-click the asset in the Project window.
* Select the asset and click the Open Stat Editor button in the Inspector.

***

# Sections of the editor
The stat editor is how you are able to create and customize stat profiles and their stats. The following covers the different parts that make up the stats editor.

## Stat Profile Templates
At the top left of the editor you can select, create, edit, duplicate or delete profile templates. Whenever a profile is created when a template has been selected will have all of the templates stats added to the profile. It allows for eaasily adding all the stats that you know a profiles asset will contained regularly. 

## Stat Profiles
Stat profiles allows for defining a list of stats and can very from each other. It makes it easy to add things like difficulty modes to the game. You can also create a profile template from a stat profile by right clicking it and and clicking "Create Profile Template".

## Stats
Stats are the main data structure used by the stat manager.

## Stat Properties
The properties section of the editor will display all of the editable fields of a stat. It contains the following properties you can edit.

### Stat ID
The identifir of the stat that will be used when you want to get the value of the stat.

### Stat Type
The type of the stat. The stat can be either a intger or a floating point number. Other data types are not supported with the stat editor.

### Base Value
The starting value of the stat that will be changed depending on the stat modifiers applied to the stat.

### Stat Modifiers
A foldout list that contains all stat modifiers that have been added to the current stat. Modifiers will affect the value returned when getting the value of a stat. For example, a user could create a custom enemies killed modifer that increases the value the more enemies that are killed in the game.