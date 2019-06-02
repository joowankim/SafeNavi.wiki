# Public Member Functions
**type** | **function** | **details**
---|---|---
_constructor_ | **GpsService ()** | constructor of GpsService
_constructor_ | **GpsService (Context context, MessageHandler msgService)** | constructor of GpsService
_Location_ | **getLocation ()** | get current location
_void_ | **stopUsingGPS ()** | stop GPS service
_double_ | **getLatitude ()** get latitude value
_double_ | **getLongitude ()** | get longitude value
_boolean_ | **isGetLocation ()** | check GPS service or wifi is ON/OFF
_void_ | **showSettingAlert ()** | show alert window
_IBinder_ | **onBind (Intent intent)** | 
_void_ | **onLocationChanged (Location location)** | check the current location is changed and change current location information sending the location information to Bluetooth glasses
_void_ | **onStatusChanged (String provider, int status, Bundle extras)** |  
_void_ | **onProviderEnabled (String provider)** |
_void_ | **onProviderDisabled (String provider)** | 
_synchronized void_ | **setDest (TMapPoint src, TMapPoint des)** | set destination from current location in roadGuide obejct
_String_ | **updateGuide (TMapPoint dest)** | sending message that has information of turn types on the current location to Bluetooth glasses

# Protected Attributes
**type** | **attribute** | **details**
---|---|---
_LocationManager_ | **locationManage** | location manager

# Private Member Functions
**type** | **function** | **details**
_void_ | **sendBroadcast(double la, double lo)** | broadcast current location

# Private Attributes
**type** | **attribute** | **details**
---|---|---
_Context_ | **mContext** = null | context
_TMapData_ | **tMapData** = new TMapData() | TMap API data
_TMapPoint_ | **myLocation** = null | current location
_TMapPoint_ | **end** = null | target location
_MessageHandler_ | **mMessageHandler** = null | whenever changing location, trying bluetooth communication
_RoadGuide_ | **roadGuide** = null | roadGuide object

# Static Private Attributes
**type** | **attribute** | **details**
---|---|---
_static final String_ | **TAG** = "GPS_TEST" | debugging
_static final long_ | **MIN_DISTANCE_CHANGE_FOR_UPDATES** = 10 | minimum distance for updating GPS information : 10m
_static final long_ | **MIN_TIME_BW_UPDATES** = 1000 * 1 | minimum time for updating GPS information : 1 second

# Constructor & Destructor Documentation
> ## GpsService() [1/2]
>> ###### hi.world.hello.myapplication.GpsService.GpsService	(		)	
> * constructor of GpsService

> ## GpsService() [2/2]
>> ###### hi.world.hello.myapplication.GpsService.GpsService	(	Context 	context,
MessageHandler 	msgService 
)		
> * constructor of GpsService
> * __Parameters__
>   - context	context
>   - msgService	message handler service

# Member Function Documentation
> ## getLatitude()
>> ###### double hi.world.hello.myapplication.GpsService.getLatitude	(		)	
> * get latitude value
> * __Returns__
>    - latitude

> ## getLocation()
>> ###### Location hi.world.hello.myapplication.GpsService.getLocation	(		)	
> * get current location
>   1. getting GPS information
>   1. getting current network state value
>   1. get location values from network information
> * __Returns__
>    - current location

> ## getLongitude()
> ###### double hi.world.hello.myapplication.GpsService.getLongitude	(		)	
> * get longitude value
> * __Returns__
>    - longitude

> ## isGetLocation()
>> ###### boolean hi.world.hello.myapplication.GpsService.isGetLocation	(		)	
> * check GPS service or wifi is ON/OFF
> * __Returns__
>    - current location

> ## onBind()
>> ###### IBinder hi.world.hello.myapplication.GpsService.onBind	(	Intent 	intent	)

> ## onLocationChanged()
>> ###### void hi.world.hello.myapplication.GpsService.onLocationChanged	(	Location 	location	)	
> * check the current location is changed and change current location information sending the location information to Bluetooth glasses

> ## onProviderDisabled()
>> ###### void hi.world.hello.myapplication.GpsService.onProviderDisabled	(	String 	provider	)

> ## onProviderEnabled()
> ###### void hi.world.hello.myapplication.GpsService.onProviderEnabled	(	String 	provider	)	

> ## onStatusChanged()
>> ###### void hi.world.hello.myapplication.GpsService.onStatusChanged	(	String 	provider,
int 	status,
Bundle 	extras 
)	

> ## sendBroadcast()
>> ###### `private` void hi.world.hello.myapplication.GpsService.sendBroadcast	(	double 	la,
double 	lo 
)		
> * broadcast current location
> * __Parameters__
>   - la	latitude
>   - lo	longitude

> ## setDest()
>> ###### synchronized void hi.world.hello.myapplication.GpsService.setDest	(	TMapPoint 	src,
TMapPoint 	des 
)		
> * set destination from current location in roadGuide obejct
> * __Parameters__
>   - src	current location
>   - des	destination location

> ## showSettingAlert()
>> ###### void hi.world.hello.myapplication.GpsService.showSettingAlert	(		)	
> * show alert window
>   - showing alert window alerting current GPS state
>   - move to setting window for GPS setting

> ## stopUsingGPS()
>> ###### void hi.world.hello.myapplication.GpsService.stopUsingGPS	(		)	
> * stop GPS service

> ## updateGuide()
>> ###### String hi.world.hello.myapplication.GpsService.updateGuide	(	TMapPoint 	dest	)	
> * sending message that has information of turn types on the current location to Bluetooth glasses
> * __Parameters__
>   - dest	destinatio location information
> * __Returns__
>   - msg sent message

# Member Data Documentation
> ### end
> ###### `private` TMapPoint hi.world.hello.myapplication.GpsService.end = null
> * target location

> ### locationManager
> ###### `protected` LocationManager hi.world.hello.myapplication.GpsService.locationManager
> * location manager

> ### mContext
> ###### `private` Context hi.world.hello.myapplication.GpsService.mContext = null
> * context

> ### MIN_DISTANCE_CHANGE_FOR_UPDATES
> ###### `static` `private` final long hi.world.hello.myapplication.GpsService.MIN_DISTANCE_CHANGE_FOR_UPDATES = 10
> * minimum distance for updating GPS information : 10m

> ### MIN_TIME_BW_UPDATES
> ###### `static` `private` final long hi.world.hello.myapplication.GpsService.MIN_TIME_BW_UPDATES = 1000 * 1
> * minimum time for updating GPS information : 1 second

> ### mMessageHandler
> ###### `private` MessageHandler hi.world.hello.myapplication.GpsService.mMessageHandler = null
> * whenever changing location, trying bluetooth communication

> ### myLocation
> ###### `private` TMapPoint hi.world.hello.myapplication.GpsService.myLocation = null
> * current location

> ### roadGuide
> ###### `private` RoadGuide hi.world.hello.myapplication.GpsService.roadGuide = null
> * roadGuide object

> ### TAG
> ###### `static` `private` final String hi.world.hello.myapplication.GpsService.TAG = "GPS_TEST"
> * debugging

> ### tMapData
> ###### `private` TMapData hi.world.hello.myapplication.GpsService.tMapData = new TMapData()
> * TMap API data