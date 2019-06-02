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
