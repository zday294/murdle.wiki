The MurderCase class contains all the data for a case. 

# Properties

Name | Data Type | Description
--|--|--
title | `String`| The title of the case
description | `String` | The introduction for the case 
personList | `List<Person>` | A list of all the Persons who may have committed the murder

# Methods

## getSuspectListByType

*Returns a `List<Suspect>`*

Get the suspect list associated with a SuspectType

**Parameters**
Name | Data Type | Description
--|--|--
type | `SuspectType` | The associated type of the suspect list needed



# JSON Structure

Please see the Case File page for details.

# Uses

The GameStateManager has a MurderCase that is populated when loading. 