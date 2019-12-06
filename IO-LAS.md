This module provides classes and functions for reading and writing ASPRS LAS (*.las*) and LAZ (*.laz*) files. It makes use of [LASlib](https://github.com/LAStools/LAStools/tree/master/LASlib) to do so. Please refer to the [ASPRS LAS file specification](http://www.asprs.org/wp-content/uploads/2019/03/LAS_1_4_r14.pdf) for more information about this file format. 

# Things you should know about ASPRS LAS
* There are multiple version (1.0 - 1.4). Each version adds new point formats. Backward compatibility is maintained.
* There are, within a single ASPRS LAS version, multiple point formats. Each point format defines possible point attributes. For example, the following point formats have RGB color: 2, 3, 5, 7, 8, 10.
* A file consist of 4 parts:
  * Public Header (Point count, offset, meta data, etc.)
  * Zero or more Variable Length Records (VLRs)
  * Point Record Data (coordinates, colors, classification, etc.)
  * Zero or more Extended Variable Length Records (EVLRs)

| Point Data Format | GPS Time | RGB (color) | Wave Packet | NIR | Since version |
| :--: | :-: | :-: | :-: | :-: | :--: |
| 0  |   |   |   |   | 1.0 |
| 1  | X |   |   |   | 1.0 |
| 2  |   | X |   |   | 1.2 |
| 3  | X | X |   |   | 1.2 |
| 4  | X |   | X |   | 1.3 |
| 5  | X | X | X |   | 1.3 |
| 6  | X |   |   |   | 1.4 |
| 7  | X | X |   |   | 1.4 |
| 8  | X | X |   | X | 1.4 |
| 9  | X |   | X |   | 1.4 |
| 10 | X | X | X |   | 1.4 |

# Things you should know about LASlib
* There is not a lot of documentation available. The best way to learn LASlib is by looking at the [examples](https://github.com/LAStools/LAStools/tree/master/LASlib/example) and debugging them.
* Files can be read with classes `LASReadOpener` with `LASReader`.
* Files can be written with classes `LASWriteOpener` and `LASWriter` 
* Point coordinates are stored as integer values (32 bit). They are converted to floating points (64 bit) through a scale factor. This scale factor is a floating point (for example 0.001) and defines the precision of the points. Next to that, an offset (64 bit floating point) is also applied. The class responsible to converting between integer and floating point coordinates is `LASQuantizer`.