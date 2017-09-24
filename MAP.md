| Offsets (hex) | Data type | Name |
|------------------------------------------------------------------------------------------------------------------|----------------------------|--------------|
| 0x00 | char[3] | signature |
| 0x03 | char[5] | version |
| 0x08 | null-terminated string(64) | mission_name |
| 0x48 | byte | size_x |
| 0x49 | byte | size_y |
| 0x4A | MapTile[size_x][size_y] | tiles |
| ![](http://chart.apis.google.com/chart?cht=tx&chl=%5Ctext%7Boff%20%3D%200x4A%20%2B%20%7D%5Csum%5Climits_%7Bi%2Cj%7D%20%5Ctext%7Btiles%7D%5Bi%5D%5Bj%5D.%5Ctext%7Bsize%7D) | int | ptr_to_objects_arr |
| off + 0x04 | int | ptr_to_smth2_arr
| off + 0x08 | int | size_of_objects_arr
| off + 0x0C | MapObject[size_of_objects_arr] | objects
| ...