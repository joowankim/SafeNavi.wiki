# Arduino File
**type**|**function** | **details**
---|---|---
_void_ | `setup()` | make set up for serial communication and display something on OLED.
-void_ | `loop()` | if bluetooth is available, keep receiving data from application

# More Details
> ## `op.startsWith("0")`
>> we receive data from the application such like `0,0` or `1,240`. `0` means the data is about direction, `1` means the data is about distance to destination