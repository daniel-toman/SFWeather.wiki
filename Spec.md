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
Properties:
* **NeighborhoodCoords** (struct)
    * [**locations**] (array of Locations)
        * **Location** (struct):
            * **name** (string)
            * **coord** (CLLocationCoordinate2D)
 