# Classes
**class** | **details**
---|---
`ConnectedThread` | get inputstream and outputstream of bluetoothSocket
`ConnectThread` | get a BluethoothSocket to connect with the given BluetoothDevice 

# Public Member Functions
**type** | **function** | **details**
---|---|---
_constructor_ | `BluetoothService (Activity ac, Handler h)` | constructor
_luetoothAdapter_ | `getBtAdapter ()` | get bluetooth adapter
_boolean_ | `getDeviceState ()` | Check the Bluetooth support
_void_ | `enableBluetooth ()` | Check the enabled Bluetooth
_void_ | `scanDevice ()` | Available device search
_void_ | `getDeviceInfo (Intent data)` | after scanning and get device info
_synchronized int_ | `getState ()` | get the state of Bluetooth
_synchronized void_ | `start ()` | connection start
_synchronized void_ | `connect (BluetoothDevice device)` | Initialize ConnectThread (remove connection of device)
_synchronized void_ | `connected (BluetoothSocket socket, BluetoothDevice device)` | Initialize ConnectedThread
_synchronized void_ | `stop ()` | all thread stop
_void_ | `write (byte[] out)` | writing values (sending part)

# Member Function Documentation
> ## `connect()`
>> ###### synchronized void hi.world.hello.myapplication.BluetoothService.connect ( BluetoothDevice device)
> * Initialize ConnectThread (remove connection of device)
> * if this device is connected sth, it cancel any thread attempting to make a connection and it cancel any thread currently running a connection
> * __Parameters__
>    - _**device**_	device name that will be tried to connect

> ## `connected()`
>> ###### synchronized void hi.world.hello.myapplication.BluetoothService.connected	(	BluetoothSocket 	socket, BluetoothDevice 	device)		
> * Initialize ConnectedThread.
> * __Parameters__
>   - _**socket**_	it is used to connect devices
>   - _**device**_	target device name

> ## `connectionFailed()`
>> ###### `private` void hi.world.hello.myapplication.BluetoothService.connectionFailed	(		)	
> * setting that connection state is failed

> ## `connectionLost()`
>> ###### `private` void hi.world.hello.myapplication.BluetoothService.connectionLost	(		)	
> * setting that connection state is lost

> ## `nableBluetooth()`
>> ###### void hi.world.hello.myapplication.BluetoothService.enableBluetooth	(		)	
> * Check the enabled Bluetooth.

> ## `getBtAdapter()`
>> ###### BluetoothAdapter hi.world.hello.myapplication.BluetoothService.getBtAdapter	(		)	
> * get bluetooth adapter

> ## `getDeviceInfo()`
>> ###### void hi.world.hello.myapplication.BluetoothService.getDeviceInfo	(	Intent 	data	)	
> * after scanning and get device info
> * get the MAC addresses of each device that can be connected and objects of the devices
> * __Parameters__
>   - _**data**_	device list that can be connected through bluetooth

> ## `getDeviceState()`
>> ###### boolean hi.world.hello.myapplication.BluetoothService.getDeviceState	(		)	
> * Check the Bluetooth support.
> * __Returns__
>   - current Bluetooth state of device

> ## `getState()`
>> ###### synchronized int hi.world.hello.myapplication.BluetoothService.getState	(		)	
> * get the state of Bluetooth

> ## `scanDevice()`
>> ###### void hi.world.hello.myapplication.BluetoothService.scanDevice	(		)	
> * Available device search.

> ## `setState()`
>> ###### `private` synchronized void hi.world.hello.myapplication.BluetoothService.setState	(	int 	state	)	
> * set the state of Bluetooth
> * __Parameters__
>   - _**state**_ current state

> ## `start()`
>> ###### synchronized void hi.world.hello.myapplication.BluetoothService.start	(		)	
> * connection start
> * if mConnectThread is null, it cancel any thread attempting to make a connection if mConnectedThread is null, it cancel any thread currently running a connection

> ## `stop()`
>> ###### synchronized void hi.world.hello.myapplication.BluetoothService.stop	(		)	
> * all thread stop

> ## `write()`
>> ###### void hi.world.hello.myapplication.BluetoothService.write	(	byte [] 	out	)	
> * writing values (sending part)
> * __Parameters__
>   - _**out**_ sent message string

# Member Data Documentation
> ### btAdapter 
> ###### `private` BluetoothAdapter hi.world.hello.myapplication.BluetoothService.btAdapter
> * bluetooth adapter

> ### mActivity
> ###### `private` Activity hi.world.hello.myapplication.BluetoothService.mActivity
> * context

> ### mConnectedThread
> ###### `private` ConnectedThread hi.world.hello.myapplication.BluetoothService.mConnectedThread
> * check the state of connection

> ### mConnectThread
> ###### `private` ConnectThread hi.world.hello.myapplication.BluetoothService.mConnectThread
> * connection thread

> ### mHandler
> ###### `private` Handler hi.world.hello.myapplication.BluetoothService.mHandler
private
> * message handler

> ### mState
> ###### `private` int hi.world.hello.myapplication.BluetoothService.mState
> * represent current state

> ### MY_UUID
> ###### `static` `private` final UUID hi.world.hello.myapplication.BluetoothService.MY_UUID
> * RFCOMM Protocol.
>> Initial value: `= UUID.fromString("your UUID KEY")`

> ### REQUEST_CONNECT_DEVICE
> ###### `static` `private` final int hi.world.hello.myapplication.BluetoothService.REQUEST_CONNECT_DEVICE = 1
> * Intent request code.
>    - request

> ### REQUEST_ENABLE_BT
> ###### `static` `private` final int hi.world.hello.myapplication.BluetoothService.REQUEST_ENABLE_BT = 2
> * permission

> ### STATE_CONNECTED
> ###### `static` final int hi.world.hello.myapplication.BluetoothService.STATE_CONNECTED = 3
> * now connected to a remote

> ### STATE_CONNECTING
> ###### `static` final int hi.world.hello.myapplication.BluetoothService.STATE_CONNECTING = 2
> * now initiating an outgoing

> ### STATE_LISTEN
> ###### `static` final int hi.world.hello.myapplication.BluetoothService.STATE_LISTEN = 1
> * now listening for incoming

> ### STATE_NONE
> ###### `static` final int hi.world.hello.myapplication.BluetoothService.STATE_NONE = 0
> * we're doing nothing

> ### TAG
> ###### `static` `private` final String hi.world.hello.myapplication.BluetoothService.TAG = "BluetoothService"
> * for Debugging