# Design

A case data file is a json file with all the data necessary to load a level on main gameplay page. It includes the following data fields in a json object. Fields marked with an asterisk(*) are optional.

`title` - A string with the title of the case
`description` - A string giving the story context of the case
`personList` - A list of json objects of the `person` data structure. Please see the Person page for documentation on that structure
`weaponList` - A list of json objects of the `weapon` data structure. Please see the Weapon page for documentation on that structure
`locationList` - A list of json objects of the `location` data structure. Please see the Location page for documentation on that structure
`motiveList`* - A list of json objects of the `motive` data structure. Please see the Motive page for documentation on that structure
`clueList` - A list of strings detailing clues for the case
`hint` - A string with the hint for the case
`resolution` - A json object of the `resolution` data structure. Please see the Resolution page for documentation on that structure

Case data files are stored in the data.cases package under resources. The recommended file name for a case data file is the title of the case, all lowercase, and the spaces replaced with dashes. For example, a case titled "The Case of the Murder" should have the file name `the-case-of-the-murder.json`. 

The `personList`, `weaponList`, `locationList`, and (if included) `motiveList` fields should all be of the same length. 

# Usage

Case data files are loaded by the GameStateManager when a level is selected. 
Case data file names are included in the levels.json file as part of the `level` data structure. Please see the Level page for documentation on that structure. 