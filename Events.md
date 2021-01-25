Events will be listed in alphabetical order using the following format:
| Category | Return | Event (parameters) | Description |
| --- | --- | --- | --- |
| category | **type** | SomeEvent(**type** par1, **type** par2, ...) | desc |

Where:

- **category** - The event's category.
- **type** - Variable data type.
- **SomeEvent** - Event name.
- **par** - Parameters.
- **desc** - Short description on the event. Not present for every event, as many are self explanatory.

Return indicates whether it is possible to push a value into the DLL, to change certain behaviours.

Most of the events will require the modder to enable them using CustomModOptions. See [CustomModOptions.xml](https://github.com/LoneGazebo/Community-Patch-DLL/blob/master/Community%20Patch/Core%20Files/Core%20Tables/CustomModOptions.xml) for more information.

Events can be subscribed by using `GameEvents.SomeEvent.Add(SomeFunction)`. Regular events can also be fired through a dot by using `GameEvents.SomeEvent(<args>)`. This will invoke all subscribers with the provided arguments.