## BaseModel
Carries default save/load state and delete+ondelete methods. Used for inheritance.

## Parking
Parking object, basically this one is SlotSet objects manager.

Public methods:


    addSlots({name},{quantity},{tagqueue})

Add new SlotSet to parking.

* `{name}` - name for SlotSet, SlotSets are being saved in context of parking, linked by `{name}`
* `{quantity}` - number of positions for SlotSet
* `{tagqueue}` - queue of tags, only vehicles with these tags are ordered to park on slots, queue also represents priority (left-to-right)

-

    register({vehicle})

Register vehicle on parking. Returns true on success (parking managed to find slot for vehicle and placed one there), otherwise returns false

* `{vehicle}` - reference on Vehicle object

-

    clear()

Deletes all vehicles that currently present on parking

Note: method does DELETE parking vehicles, but it does not touch any other vehicles

-

    yieldState()

Prints current parking (and it's SlotSets) status into console



## SlotSet

## Tag

## Vehicle
