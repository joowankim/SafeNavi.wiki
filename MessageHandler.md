# Public Member Functions
**type** | **function** | **details**
---|---|---
_constructor_ | **MessageHandler ()** |	constuctor of MessageHandler
_constructor_ | **MessageHandler (Activity ac, BluetoothService btService)** | 	constructor of MessageHandler
_void_ | **onCreate ()** | initialize MessageHandler
_int_ | **onStartCommand (Intent intent, int flags, int startId)** |
_BluetoothService_ | **getmBluetoothService ()** | get current Bluetooth service
_void_ | **sendMessage (String message)** | send message to Bluetooth glasses
_void_ | **onDestroy ()** | stop BluetoothService
_IBinder_ | **onBind (Intent intent)** |

# Private Member Functions
**type** | **function** | **details**
---|---|---
_void_ | **setupComm ()** | initialize MessageHandler
_void_ | **ensureDiscoverable ()** | Makes this device discoverable for 300 seconds ( 5 minutes )
_void_ | **connectDevice (Intent data)** | make Bluetooth connection

# Private Attributes
**type** | **attribute** | **details**
---|---|---
_BluetoothAdapter_ | **mBluetoothAdapter** = null | Local Bluetooth adapter
_BluetoothService_ | **mBluetoothService** = null | Member object for the bluetooth services
_Activity_ | **mActivity** | context

# Static Private Attributes
_static final String_ | **TAG** = "MessageHandler" | debugging

# Constructor & Destructor Documentation
> ## MessageHandler() [1/2]
>> ###### hi.world.hello.myapplication.MessageHandler.MessageHandler	(		)	
> * constructor of MessageHandler

> ## MessageHandler() [2/2]
>> ###### hi.world.hello.myapplication.MessageHandler.MessageHandler	(	Activity 	ac, BluetoothService 	btService )		
> *constructor of MessageHandler
> * __Parameters__
>   - ac	context
>   - btService	current BluetoothService

# Member Function Documentation
> ## connectDevice()
>> ###### `private` void hi.world.hello.myapplication.MessageHandler.connectDevice	(	Intent 	data	)	
> * make Bluetooth connection

> ## ensureDiscoverable()
>> ###### `private` void hi.world.hello.myapplication.MessageHandler.ensureDiscoverable	(		)	
> * Makes this device discoverable for 300 seconds ( 5 minutes )

> ## getmBluetoothService()
>> ###### BluetoothService hi.world.hello.myapplication.MessageHandler.getmBluetoothService	(		)	
> * get current Bluetooth service

> ## onBind()
>> ###### IBinder hi.world.hello.myapplication.MessageHandler.onBind	(	Intent 	intent	)	

> ## onCreate()
>> ###### void hi.world.hello.myapplication.MessageHandler.onCreate	(		)	
> * initialize MessageHandler

> ## onDestroy()
>> ###### void hi.world.hello.myapplication.MessageHandler.onDestroy	(		)	
> * stop BluetoothService

> ## onStartCommand()
>> ###### int hi.world.hello.myapplication.MessageHandler.onStartCommand	(	Intent 	intent, int 	flags, int 	startId )

> ## sendMessage()
>> ###### void hi.world.hello.myapplication.MessageHandler.sendMessage	(	String 	message	)	
> * send message to Bluetooth glasses
>   - Check that we're actually connected before trying anything
>   - Check that there's actually something to send
>   - Get the message bytes and tell the BluetoothService to write
> * __Parameters__
>   - message	a string of text to send

> ## setupComm()
>> ###### `private` void hi.world.hello.myapplication.MessageHandler.setupComm	(		)	
> * initialize MessageHandler

# Member Data Documentation
> ### mActivity
> ###### `private` Activity hi.world.hello.myapplication.MessageHandler.mActivity
> * context

> ### mBluetoothAdapter
> ###### `private` BluetoothAdapter hi.world.hello.myapplication.MessageHandler.mBluetoothAdapter = null
> * Local Bluetooth adapter

> ### mBluetoothService
> ###### `private` BluetoothService hi.world.hello.myapplication.MessageHandler.mBluetoothService = null
> * Member object for the Bluetooth services

> ### TAG
> ###### `static` `private` final String hi.world.hello.myapplication.MessageHandler.TAG = "MessageHandler"
> * debugging