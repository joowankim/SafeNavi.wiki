# Public Member Functions
**type** | **function** | **details**
---|---|---
_void_ | **drawMap (final TMapView tMapView)** | drawing map
_void_ | **drawPath (final TMapView tMapView, TMapPOIItem endPoint)** | drawing path on the map
_void_| **onRequestPermissionsResult (int requestCode, String[] permissions, int[] grantResults)** | request permission for using GPS service
_void_ | **onActivityResult (int requestCode, int resultCode, Intent data)** |

# Protected Members Functions
**type** | **function** | **details**
---|---|---
_void_ | **onCreate (Bundle savedInstanceState)** | task of main activity
_void_ | **onResume ()** |
_void_ | **onPause ()** |

# Private Member Functions
**type** | **function** | **details**
---|---|---
_void_ | **makePOIList (final TMapData tMapData, final String searchPoint)** | make real-time POI list
_void_ | **findPOI (TMapData tMapData, String searchPoint)** | adding searched list
_void_ | **hideKeyboard ()** | make keyboard invisible
_void_ | **callPermission ()** | call permission for using GPS service

# Private Attributes
**type** | **attribute** | **details**
---|---|---
_LinearLayout_ | **linearLayoutTmap** | for map
_TMapView_ | **tMapView** | for searching list
_List< TMapPOIItem >_ | **list** | 
_EditText_ | **des** |
_ListView_ | **listview** |
_ListViewAdapter_ | **adapter** | for drawing path
_TMapPOIItem_ | **endPOI** |
_String_ | **desPoint** |
_String_ | **choiceID** |
_boolean_ | **desInputKeyborad** = true | 
_TMapPoint_ | **myLocation** | search button
_Button_ | **searchBtn** |
_InputMethodManager_ | **imm** | stop finding path button
_Button_ | **stopBtn** | for GPS service
_final int_ | **PERMISSIONS_ACCESS_FINE_LOCATION** = 1000 |
_final int_ | **PERMISSIONS_ACCESS_COARSE_LOCATION** = 1001 |
_boolean_ | **isAccessFineLocation** = false |
_boolean_ | **isAccessCoarseLocation** = false |
_boolean_ | **isPermission** = false | GPS Tracker class
_GpsService_ | **gps** |  
_MessageHandler_ | **msgService** = null |
_BluetoothService_ | **btService** = null |
_Button_ | **connectBtn** | 
_Button_ | **sendBtn** |
_final Handler _ | **mHandler** | message handler between devices
_Button_ | **guideBtn** |
_BroadcastReceiver_ | **mMessageReceiver** |

# Static Private Attributes
**type** | **attribute** | **details**
---|---|---
_static final int_ | **REQUEST_CONNECT_DEVICE** = 1 |
_static final int_ | **REQUEST_ENABLE_BT** = 2 | Bluetooth service

# Member Function Documentation
> ## callPermission()
>> ###### `private` void hi.world.hello.myapplication.MainActivity.callPermission	(		)
> * call permission for using GPS service

> ## drawMap()
>> ###### void hi.world.hello.myapplication.MainActivity.drawMap	(	final TMapView 	tMapView	)	
> * drawing map
> * __Parameters__
>   - tMapView map view in Tmap

> ## drawPath()
>> ###### void hi.world.hello.myapplication.MainActivity.drawPath	(	final TMapView 	tMapView, TMapPOIItem 	endPoint )		
> * drawing path on the map
> * __Parameters__
>   - tMapView	map view in TMap
>   - endPoint	destination location

> ## findPOI()
>> ###### `private` void hi.world.hello.myapplication.MainActivity.findPOI	(	TMapData 	tMapData, String 	searchPoint )		
> * adding searched list
> * __Parameters__
>   - tMapData	Tmap Data
>   - searchPoint searched location

> ## hideKeyboard()
>> ###### `private` void hi.world.hello.myapplication.MainActivity.hideKeyboard	(		)	
> * make keyboard invisible

> ## makePOIList()
>> ###### `private` void hi.world.hello.myapplication.MainActivity.makePOIList	(	final TMapData 	tMapData, final String 	searchPoint )		
> * make real-time POI list
> * __Parameters__
>   - tMapData	Tmap data
>   - searchPoint searched point

> ## onActivityResult()
>> ###### void hi.world.hello.myapplication.MainActivity.onActivityResult	(	int 	requestCode, int 	resultCode, Intent 	data )	

> ## onCreate()
>> ###### `protected` void hi.world.hello.myapplication.MainActivity.onCreate	(	Bundle 	savedInstanceState	)	
> * task of main activity
>   - drawing map
>   - create BluetoothService
>   - create list of search address
>   - marking user's location on this map
>   - get permission for GPS service
>   - drawing path on the map

> ## onPause()
>> ###### void hi.world.hello.myapplication.MainActivity.onPause	(		)	

> ## onRequestPermissionsResult()
>> ###### void hi.world.hello.myapplication.MainActivity.onRequestPermissionsResult	(	int 	requestCode, String [] 	permissions, int [] 	grantResults )		
> * request permission for using GPS service

> ## onResume()
>> ###### `protected` void hi.world.hello.myapplication.MainActivity.onResume	(		)	

# Member Data Documentation
> ### adapter
> ###### `private` ListViewAdapter hi.world.hello.myapplication.MainActivity.adapter
> * for drawing path

> ### btService
> ###### `private` BluetoothService hi.world.hello.myapplication.MainActivity.btService = null

> ### choiceID
> ###### `private` String hi.world.hello.myapplication.MainActivity.choiceID

> ### connectBtn
> ###### `private` Button hi.world.hello.myapplication.MainActivity.connectBtn

> ### des
> ###### `private` EditText hi.world.hello.myapplication.MainActivity.des

> ### desInputKeyborad
> ###### `private` boolean hi.world.hello.myapplication.MainActivity.desInputKeyborad = true

> ### desPoint
> ###### `private` String hi.world.hello.myapplication.MainActivity.desPoint

> ### endPOI
> ###### `private` TMapPOIItem hi.world.hello.myapplication.MainActivity.endPOI

> ### gps
> ###### `private` GpsService hi.world.hello.myapplication.MainActivity.gps

> ### guideBtn
> ###### `private` Button hi.world.hello.myapplication.MainActivity.guideBtn

> ### imm
> ###### `private` InputMethodManager hi.world.hello.myapplication.MainActivity.imm
> * stop finding path button

> ### isAccessCoarseLocation
> ###### `private` boolean hi.world.hello.myapplication.MainActivity.isAccessCoarseLocation = false

> ### isAccessFineLocation
> ###### `private` boolean hi.world.hello.myapplication.MainActivity.isAccessFineLocation = false

> ### isPermission
> ###### `private` boolean hi.world.hello.myapplication.MainActivity.isPermission = false
> * GPS Tracker class

> ### linearLayoutTmap
> ###### `private` LinearLayout hi.world.hello.myapplication.MainActivity.linearLayoutTmap
> * for map

> ### list
> ###### `private` List<TMapPOIItem> hi.world.hello.myapplication.MainActivity.list

> ### listview
> ###### `private` ListView hi.world.hello.myapplication.MainActivity.listview

> ### mHandler
> ###### `private` final Handler hi.world.hello.myapplication.MainActivity.mHandler
> * message handler between devices
>> Initial value:
```
= new Handler() {
        @Override
        public void handleMessage(Message msg) {
            super.handleMessage(msg);
        }
    }
```

> ### mMessageReceiver
> ###### `private` BroadcastReceiver hi.world.hello.myapplication.MainActivity.mMessageReceiver
>> Initial value:
```
= new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            
            double la = intent.getDoubleExtra("latitude", Double.MIN_VALUE);
            double lo = intent.getDoubleExtra("longitude", Double.MIN_VALUE);
            myLocation.setLatitude(la);
            myLocation.setLongitude(lo);
            tMapView.setLocationPoint(myLocation.getLongitude(), myLocation.getLatitude());
            Log.d("receiver", "location: " + la + ", " + lo);
            Toast.makeText(getApplicationContext(), "현재 위치 : " + la + ", " + lo, Toast.LENGTH_SHORT).show();
        }
    }
```

> ### msgService
> ###### `private` MessageHandler hi.world.hello.myapplication.MainActivity.msgService = null

> ### myLocation
> ###### `private` TMapPoint hi.world.hello.myapplication.MainActivity.myLocation
> * search button

> ### PERMISSIONS_ACCESS_COARSE_LOCATION
> ###### `private` final int hi.world.hello.myapplication.MainActivity.PERMISSIONS_ACCESS_COARSE_LOCATION = 1001

> ### PERMISSIONS_ACCESS_FINE_LOCATION
> ###### `private` final int hi.world.hello.myapplication.MainActivity.PERMISSIONS_ACCESS_FINE_LOCATION = 1000

> ### REQUEST_CONNECT_DEVICE
> ###### `static` `private` final int hi.world.hello.myapplication.MainActivity.REQUEST_CONNECT_DEVICE = 1

> ### REQUEST_ENABLE_BT
> ###### `static` `private` final int hi.world.hello.myapplication.MainActivity.REQUEST_ENABLE_BT = 2
> * bluetooth service

> ### searchBtn
> ###### `private` Button hi.world.hello.myapplication.MainActivity.searchBtn

> ### sendBtn
> ###### `private` Button hi.world.hello.myapplication.MainActivity.sendBtn

> ### stopBtn
> ###### `private` Button hi.world.hello.myapplication.MainActivity.stopBtn
> * for GPS service

> ### tMapView
> ###### `private` TMapView hi.world.hello.myapplication.MainActivity.tMapView
> * for searching list



