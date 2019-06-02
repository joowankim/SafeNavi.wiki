# Public Member Functions
**type** | **function** | **details**
---|---|---
_constructor_ | **RoadGuide ()** | constructor of RoadGuide
_void_ | **setMyLocation (TMapPoint location)** | set current user's location
_TMapPOIItem_ | **getNextPOI ()** | get next POIT in the path to destination
_String_ | **getTurntype ()** | get turn type that user should know and do to go destination
_void_ | **changeIndex ()** | change the pointing index of POI in path. The POI should be the nearest POI from current location
_void_ | **toward (TMapPoint src, TMapPoint des)** | finding the path to destination

# Private Member Functions
**type** | **function** | **details**
---|---|---
_void_ | **setIndex ()** | set indices including last, next, line index
_void_ | **getPointAddress (TMapPoint point)** | get read address of the location
_TMapPoint_ | **stringToPoint (String str)** | convert string address to coordinate point
_void_ | **addressPOI (String address)** | get real address of POI

# Static Private Attributes
**type** | **function** | **details**
---|---|---
_static final String_ | **TAG** = "RoadGuide" | debugging

# Constructor & Destructor Documentation
> ## RoadGuide()
>> ###### hi.world.hello.myapplication.RoadGuide.RoadGuide	(		)	
> * constructor of RoadGuide

# Member Function Documentation
> ## addressPOI()
>> ###### `private` void hi.world.hello.myapplication.RoadGuide.addressPOI	(	String 	address	)	
> * get real address of POI
> * __Parameters__
>   - address	real address

> ## changeIndex()
>> ###### void hi.world.hello.myapplication.RoadGuide.changeIndex	(		)	
> * change the pointing index of POI in path. The POI should be the nearest POI from current location

> ## getNextPOI()
>> ###### TMapPOIItem hi.world.hello.myapplication.RoadGuide.getNextPOI	(		)	
> * get next POIT in the path to destination
> * __Returns__
>   - next POI in the path

> ## getPointAddress()
>> ###### `private` void hi.world.hello.myapplication.RoadGuide.getPointAddress	(	TMapPoint 	point	)	
> * get read address of the location
> * __Parameters__
>   - point	coordinate of the location

> ## getTurntype()
>> ###### String hi.world.hello.myapplication.RoadGuide.getTurntype	(		)	
> * get turn type that user should know and do to go destination

> ## setIndex()
>> ###### `private` void hi.world.hello.myapplication.RoadGuide.setIndex	(		)	
> * set indices including last, next, line index

> ## setMyLocation()
>> ###### void hi.world.hello.myapplication.RoadGuide.setMyLocation	(	TMapPoint 	location	)	
> * set current user's location
> * __Parameters__
>   - location	of user

> ## stringToPoint()
>> ###### `private` TMapPoint hi.world.hello.myapplication.RoadGuide.stringToPoint	(	String 	str	)	
> * convert string address to coordinate point
> * __Parameters__
>   - str	real address

> ## toward()
>> ###### void hi.world.hello.myapplication.RoadGuide.toward	(	TMapPoint 	src, TMapPoint 	des )		
> * finding the path to destination
> * __Parameters__
>   - des	destination information

# Member Data Documentation
> ### TAG
> ###### `static` `private` final String hi.world.hello.myapplication.RoadGuide.TAG = "RoadGuide"
> * debugging
