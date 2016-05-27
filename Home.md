Different vehicle types are made through tag system - I think it fits right here, as so you can freely add parking slots or/and new vehicle types.

Some use cases:
* `parking` - global parking object reference
* `dummy_Sedan.copy()` - get default Sedan Vehicle
* `parking.register(new Vehicle([TAG.Truck]));` - registering created vehicle on parking
* `parking.register(dummy_Disabled.copy());` - another example
* `fixtureFillScenario([quantity]);` autofill scenario, generates quantity of vehicles, each has 1 tag, also places generated vehicles on parking
* `parking.yieldState()` log parking state (in console)