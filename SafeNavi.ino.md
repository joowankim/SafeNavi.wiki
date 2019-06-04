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
>    - _**1st, 2nd parameters**_	The position of image to be drawn.
>    - _**3rd parameters**_	Name of image.
>    - _**4th, 5th parameters**_	Size of image 4th parameter is width and 5th parameter is height.
>    - _**6th parameters**_	Buffer used to draw some image in OLED display.

# DIY
> #### In this application we already made indexed 2-colors c-array image in `ssd1306.cpp` file. If you want to make more images, visit [here](https://littlevgl.com/image-to-c-array)
> #### You can make indexed 2-colors c-array image from some bmp file. then, You can get convected c file.
> #### Add the result in `ssd1306.cpp` file and give name and make it `PROGMEM`. it makes your program can be light.
> #### Finally, you can display your own image in OLED display to use `SSD1306_bitmap` function. The description about this function is given above.