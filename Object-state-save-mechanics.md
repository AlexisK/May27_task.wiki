Desired api:

* `Ref.delete()` - "correct" way to delete instance
* `Ref.addondelete(func)`
* `Ref.removeondelete(func)`
* `Ref.doondelete()` - these are for automatic dependency resolving on delete
* `Ref.saveState()` - save single object state
* `Ref.loadState()` - load single object state (if it has id)
* `Model.saveState()` - save all objects of specific model
* `Model.loadState()` - restore every possible object from db
* `window.saveState()` - save everything from db to localStorage
* `window.loadState()` - retrieve data from localStorage to db

db is `window.STORAGE`


Desired restore data process:

    window.loadState();
    Vehicle.loadState();
    Parking.loadState();
