To create a new map for WRoom, you need a text editor like Notepad for Windows.

The default file name to use is **map.wrm** but you can rename the file to anything ending with **.wrm**
The file will have many sections to define the title, the textures and the layout.  The layout of the map is defined by using a grid of number, 0 being an empty space.  For example, here is a map of a 5c5 room using the texture #1.
`
map=1,1,1,1,1<br>
map=1,0,0,0,1<br>
map=1,0,0,0,1<br>
map=1,0,0,0,1<br>
map=1,0,0,0,1<br>
map=1,1,1,1,1<br>
`

You have to make sure that you have a perfect rectangle otherwise, WRoom won't be able to use it.  Make sure that there is no spaces between the numbers.
