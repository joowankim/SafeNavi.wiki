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
> * Start device discover with the BluetoothAdapter.
>   1. Indicate scanning in the title
>   1. Turn on sub-title for new devices
>   1. If we're already discovering, stop it
>   1. Request discover from BluetoothAdapter

> ## `onCreate()`
>> ###### `protected` void hi.world.hello.myapplication.DeviceListActivity.onCreate	(	Bundle 	savedInstanceState	)	
> * show device list that can be connected
>   1. setup the window
>   1. set result CANCELED in case the user backs out
>   1. initialize the button to perform device discovery
>   1. initialize array adapter. One for already paired devices and
>   1. one for newly discovered devices
>   1. find and set up the ListView for paired devices
>   1. register for broadcasts when a device is discovered
>   1. register for broadcasts when discovery has finished
>   1. get the local bluetooth adapter
>   1. get a set of currently paired devices, add each one to the array adapter

> ## `onDestroy()`
>> ###### `protected` void hi.world.hello.myapplication.DeviceListActivity.onDestroy	(		)	
> * destroy BluetoothAdapter

# Member Data Documentation
> ### EXTRA_DEVICE_ADDRESS
> ###### `static` String hi.world.hello.myapplication.DeviceListActivity.EXTRA_DEVICE_ADDRESS = "device_address"
> * __Return__
>   - Intent extra

> ### mBtAdapter
> ###### `private` BluetoothAdapter hi.world.hello.myapplication.DeviceListActivity.mBtAdapter
> * Member fields

> ### mDeviceClickListener
> ###### `private` AdapterView.OnItemClickListener hi.world.hello.myapplication.DeviceListActivity.mDeviceClickListener
> * The on-click listener for all devices in the ListViews.
>   1. Cancel discovery because it's costly and we're about to connect
>   1. Get the device MAC address, which is the last 17 chars in the View
>   1. Create the result Intent and include the MAC address
>   1. Set result and finish this Activity
> > Initial value:
```
= new AdapterView.OnItemClickListener() {
        public void onItemClick(AdapterView<?> av, View v, int arg2, long arg3) {
            
            mBtAdapter.cancelDiscovery();
            
            String info = ((TextView) v).getText().toString();
            String address = info.substring(info.length() - 17);
            
            Intent intent = new Intent();
            intent.putExtra(EXTRA_DEVICE_ADDRESS, address);
            
            setResult(Activity.RESULT_OK, intent);
            finish();
        }
    }
```

> ### mNewDevicesArrayAdapter
> ###### `private` ArrayAdapter<String> hi.world.hello.myapplication.DeviceListActivity.mNewDevicesArrayAdapter
> * Newly discovered devices

> ### mReceiver
> ###### `private` final BroadcastReceiver hi.world.hello.myapplication.DeviceListActivity.mReceiver
> * The BroadcastReceiver that listens for discovered devices and changes the title when discovery is finished.
>   1. When discovery finds a device
>   1. Get the BluetoothDevice object from the Intent
>   1. If it's already paired, skip it, because it's been listed already
>   1. When discovery is finished, change the Activity title
>> * Initial value:
```
= new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            String action = intent.getAction();
            
            if (BluetoothDevice.ACTION_FOUND.equals(action)) {
                
                BluetoothDevice device = intent.getParcelableExtra(BluetoothDevice.EXTRA_DEVICE);
                
                if (device.getBondState() != BluetoothDevice.BOND_BONDED) {
                    mNewDevicesArrayAdapter.add(device.getName() + "\n" + device.getAddress());
                }
                
            } else if (BluetoothAdapter.ACTION_DISCOVERY_FINISHED.equals(action)) {
                setProgressBarIndeterminateVisibility(false);
                setTitle(R.string.select_device);
                if (mNewDevicesArrayAdapter.getCount() == 0) {
                    String noDevices = getResources().getText(R.string.none_found).toString();
                    mNewDevicesArrayAdapter.add(noDevices);
                }
            }
        }
    }
```

> ### TAG
> ###### `static` `private` final String hi.world.hello.myapplication.DeviceListActivity.TAG = "DeviceListActivity"
> * Tag for Log