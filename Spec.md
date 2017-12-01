View Controllers:
* **MapViewController**
* **ListViewController**

# MapViewController
Properties:
* **regionRadius** (CLLocationDistance) - _can this scale for different screen sizes?_
* **initialLocation** (CLLocation)
* **locations** (object)

Methods:
* **centerMapOnLocation**

# ListViewController
Properties:
* **locations** (object)

Methods:
* ?


# AppDelegate

* **NeighborhoodCoords** (struct)
    * [**locations**] (array of Locations)
        * **Location** (struct):
            * **name** (string)
            * **coord** (CLLocationCoordinate2D)
    * **add(Location)** (method to add new Location to list)
    * **remove(at: Int)** (method to remove Location from list)
    * **save()** (method to save list of Locations to persistent storage)



 