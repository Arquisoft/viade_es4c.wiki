The RouteViade class is the way we comunicate the different components working with routes, it's the base abstraction of those and the way we retrieve from the pod. It is composed of ItemViade's

## RouteViade
Path: /src/viade/Model/route-viade.js
* **name**: Name of the route
* _description_: Description of the route
* **items**: Points of the route

### ItemViade
Path: /src/viade/Model/item-viade.js
* _name_: Name of the point
* _description_: Description of the point
* **longitude**: Geographical longitude of the point
* **latitude**: Geographical latitude of the point
* _elevation_: Geographical altitude of the point
* _addres_: Postal address of the point (we know it's addres**s**, this mistake will be addressed (haha i'm funny) in the future)
* _postalCode_: Postal code of the point

_optionals_