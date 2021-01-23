Events will be listed in alphabetical order using the following format:
| Return | Event (parameters) | Description |
| --- | --- | --- |
| **type** | SomeEvent(**type** par1, **type** par2, ...) | desc |

Where:

- **type** - Variable data type.
- **SomeEvent** - Event name.
- **par** - Parameters.
- **desc** - Short description on the event. Not present for every event, as many are self explanatory.

Return indicates whether it is possible to push a value into the DLL, to change certain behaviours.

Events can be subscribed by using `GameEvents.SomeEvent.Add(SomeFunction)`. Regular events can also be fired through a dot by using `GameEvents.SomeEvent(<args>)`. This will invoke all subscribers with the provided arguments.