# Arduino File
**type**|**function** | **details**
---|---|---
_void_ | `setup()` | make set up for serial communication and display something on OLED.
_void_ | `loop()` | if bluetooth is available, keep receiving data from application

# More Details
> ## `op.startsWith("0")`
>> We receive data from the application such like `0,0` or `1,240`. `0` means the data is about direction, `1` means the data is about distance to destination

> ## `SSD1306_bitmap(30, 40, up_map, 16, 8, oled_buf)`
>> `SSD1306_bitmap` makes you can draw some image in OLED display.
>> this function will draw image named `up_map` in 30,40 and the size is 16 * 8 using oled_buf.
> * __Parameters__
> 
The `up_map` is defined in `ssd1306.cpp` file. The image must be indexed 2-colors formatted c-array. Of course, we already made it.