## BaseModel
Carries default save/load state and delete+ondelete methods. Used for inheritance.

## Parking
Parking object, basically this one is SlotSet objects manager.
Created parkings can be accessed from global reference `window.PARKING`.

Public methods:


    parking.addSlots({name},{quantity},{tagqueue})

Add new SlotSet to parking.

* `{name}` - name for SlotSet, SlotSets are being saved in context of parking, linked by `{name}`
* `{quantity}` - number of positions for SlotSet
* `{tagqueue}` - queue of tags, only vehicles with these tags are ordered to park on slots, queue also represents priority (left-to-right)

-

    parking.register({vehicle})

Register vehicle on parking. Returns true on success (parking managed to find slot for vehicle and placed one there), otherwise returns false

* `{vehicle}` - reference on Vehicle object

-

    parking.clear()

Deletes all vehicles that currently present on parking

Note: method does DELETE parking vehicles, but it does not touch any other vehicles

-

    parking.yieldState()

Prints current parking (and it's SlotSets) status into console

-

    parking.getDom()

Get DOM representation of parking (includes SlotSet and Vehicles)

-

Example:

    parking.register(dummy_Disabled.copy());
    parking.yieldState();

Create new Disabled vehicle and register it on parking, then print state to console.

## SlotSet
Collection of slots for vehicles, one SlotSet has many slots, but all of them share same rules on vehicle type possibly being parked. SlotSet should be used in context of it's parking, so no public methods described here.

## Tag
Lightweight model, tag representation. Using objects is better than using strings, even if object is just empty hash ( refs against strings ). Created tags can be accessed from global reference `window.TAG`.

## Vehicle
Vehicle representation. This one is only model, which does not inits itself upon creation, however it still supports one-line creation style.
Each vehicle has it's own unique id, as such vehicles with same tags have different representation.
Created vehicles can be accessed from global reference `window.VEHICLE`.

Public methods:


    vehicle.init([{id}])

Initialization of vehicle.

* `{id}` - id to init vehicle with, by default gets unique id in format `{prefix}-{index}`

-


    vehicle.copy()

Creates and inits new vehicle instance with same tags set

-


    vehicle.delete()
    
Actualy delete is BaseModel method, not Vehicle, but with current logic it is major task to delete Vehicle, so method described here.

-

Example:

    var vehicle1 = new Vehicle([TAG.Truck]).init();
    var vehicle2 = vehicle1.copy();

`vehicle1` and `vehicle2` will use same tag set `[TAG.Truck]`, but will have different ids
