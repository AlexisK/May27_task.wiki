## migrate()
Upon testing new versions it is highly recommended to run command `migrate()`

Different vehicle types are made through tag system - I think it fits right here, as so you can freely add parking slots or/and new vehicle types.

TODO:
* - Global config
* - Localization
* - Optimization (models)
* - Optimization (code)
* + State save mechanics
* + Delete dependency tracking mechanics
* + Parking dom represintation
* + Parking/SlotSet/Vehicle autosync represintation(dom)
* + Styling
* + simple fixture fill scenario
* - continuous fixture fill scenario (adds/removes cars from time to time)
* - auto-migration upon version change

Creating vehicle:
* `new Vehicle([TAG.Truck]).init()` - creating new Truck (full constructor)
* `dummy_Truck.copy()` - creating new Truck from dummy object

Parking:
* `parking` - global parking object reference
* `parking.register({vehicle-ref})` - registering vehicle on parking
* `parking.register(dummy_Disabled.copy())` - another example with new vehicle
* `parking.yieldState()` log parking state (in console)

Other:
* `fixtureFillScenario({quantity})` auto-fill scenario, generates quantity of vehicles, each has 1 random tag, also places generated vehicles on parking
* `fixtureContiniousFillScenario({quantity}[, {tag-name-list}])` continious fixture fill scenario - randomly creates/destroys cars with limit of quantity items. Optional parameter is tags list, for random generator - it can be used to alter some tag chances

Example:

    fixtureContiniousFillScenario(25, ['Truck','Sedan','Sedan','Disabled','Disabled'])

