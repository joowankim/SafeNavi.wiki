# Static Public Attributes
**type** | **attribute**
---|---
_static String_ | **EXTRA_DEVICE_ADDRESS** = "device_address"

# Protected Member Functions
**type** | **function** | **details**
---|---|---
_void_ | **onCreate (Bundle savedInstanceState)** | show device list that can be connected
_void_ | **onDestroy()** | destroy BluetoothAdapter

# Private Member Functions
**type** | **function** | **details**
---|---|---
_void_ | **doDiscovery()** | start device discover with the BluetoothAdapter

# Private Attributes
**type** | **attribute** | **details**
---|---|---
_BluetoothAdapter_ | **mBtAdapter** | Member fields
_ArrayAdapter< String >_ | **mNewDevicesArrayAdapter** | Newly discovered devices
_AdapterView.OnItemClickListener_ | **mDeviceClickListener** | The on-click listener for all devices in the ListViews
_final BroadcastReceiver_ | **mReceiver** | The BroadcastReceiver that listens for discovered devices and changes the title when discovery is finished

# Static Private Attributes
**type** | **attribute**
---|---
_static final String_ | **TAG** = "DeviceListActivity"

# Detailed Class Description
> This Activity appears as a dialog. It lists any paired devices and devices detected in the area after discovery. When a device is chosen by the user, the MAC address of the device is sent back to the parent Activity in the result Intent.

# Member Function Documentation
> ## `doDiscovery()`
>> ###### `private` void hi.world.hello.myapplication.DeviceListActivity.doDiscovery	(		)	
private
Start device discover with the BluetoothAdapter.

Indicate scanning in the title
Turn on sub-title for new devices
If we're already discovering, stop it
Request discover from BluetoothAdapter