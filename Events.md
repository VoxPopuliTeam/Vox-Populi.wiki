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

For categories:
- **Hook** - Event does not expect a value to be returned. Cannot be directly used to change or override game behaviour and calculations. A method is required to change something.
- **TestAny** - Event expects a boolean to be returned. If any of the Lua subscribed to the event returns the expected value, the game will be triggered to change.
- **TestAll** - Event expects a boolean to be returned. All Lua subscribed to the event needs to agree and return the expected value, before the game will change its behaviour.
- **Value** - Event expects an integer to be returned. The integers returned by all Lua subscribed to the event are added together, and the sum increments or overrides a calculation in the game (see each event). If more than one subscriber returns a value for an event that overrides, the sum is used.

The return column indicates the data type the event expects to be returned.

Most of the events will require the modder to enable them using CustomModOptions (all event options are off by default). See [NewCustomModOptions.xml](https://github.com/LoneGazebo/Community-Patch-DLL/blob/master/(1)%20Community%20Patch/Database%20Changes/NewCustomModOptions.xml) for which option enables which events.

Events can be subscribed by using `GameEvents.SomeEvent.Add(SomeFunction)` and unsubscribed with `GameEvents.SomeEvent.Remove(SomeFunction)` or `GameEvents.SomeEvent.RemoveAll()`; `GameEvents.SomeEvent.Count()` returns the number of subscribers. Events can also be fired from Lua with `GameEvents.SomeEvent.Call(<args>)`, which invokes all subscribers with the provided arguments; `GameEvents.SomeEvent.TestAll(<args>)`, `.TestAny(<args>)` and `.Accumulate(<args>)` fire them the same way and return the combined result. `GameEvents.SomeEvent(<args>)` (without `.Call`) raises an error.