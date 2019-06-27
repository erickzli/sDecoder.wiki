# line_decoder.hh

### `void decodeLinePattern(char **cursor, std::string &jstring, int level,  int type, std::string property)`
* 功能 ⚙️

此函数是解码Line Pattern的主函数。
* 输入 📥
	* `cursor`  _See Public Param_
	* `jstring` _See Public Param_
	* `level` _See Public Param_
	* `type`：整型数`int`，解码的类型：
		* `0`：普通图层解码；
		* `1`：Mask Symbol解码。
	* `property`：字符串`std::string`，表示线的角色，比如“Outline”。
* `jstring` 键值对 🧲
```json
{
    "name": "Outline",
    "numberOfLineLayers": #int,
    "lineLayer": [
        {#line}
    ],
    "lineLayerActiveness": [
        #int,
        ...
    ],
    "lineLayerLock": [
        #int,
        ...
    ]
}
```


### `void decodeSimpleLine(char **cursor, std::string &jstring, int level)`
* 功能 ⚙️

此函数乃是Simple Line的解码函数。
* 输入 📥
	* `cursor`  _See Public Param_
	* `jstring` _See Public Param_
	* `level` _See Public Param_
* `jstring` 键值对 🧲
```json
{
    "number": #int,
    "type": "Simple Line",
    "color_simpleLineColor": {#colorPattern},
    "width": #double,
    "style": #lineStyle
}
```


### `void decodeCartoLine(char **cursor, std::string &jstring, int level)`
* 功能 ⚙️

此函数乃是Cartographical Line的解码函数。
* 输入 📥
	* `cursor`  _See Public Param_
	* `jstring` _See Public Param_
	* `level` _See Public Param_
* `jstring` 键值对 🧲
```json
{
    "number": #int,
    "type": "Cartographic Line",
    "lineCaps": #lineCaps,
    "lineJoins": #lineJoins,
    "cartographicLineWidth": #double,
    "propertiesOffset": #double,
    "color_cartographicLineColor": {#colorPattern},
    "template": {#templatePattern}
}
```


### `void decodeHashLine(char **cursor, std::string &jstring, int level)`
* 功能 ⚙️

此函数乃是Hash Line的解码函数。
* 输入 📥
	* `cursor`  _See Public Param_
	* `jstring` _See Public Param_
	* `level` _See Public Param_
* `jstring` 键值对 🧲
```json
{
    "number": #int,
    "type": "Hash Line",
    "hashLineAngle": #double,
    "lineCaps": #lineCaps,
    "lineJoins": #lineJoins,
    "cartographicLineWidth": #double,
    "propertiesOffset": #double,
    "lineSymbol": {#linePattern},
    "color_cartographicLineColor": {#colorPattern},
    "template": {#templatePattern}
}
```


### `void decodeMarkerLine(char **cursor, std::string &jstring, int level)`
* 功能 ⚙️

此函数乃是Marker Line的解码函数。
* 输入 📥
	* `cursor`  _See Public Param_
	* `jstring` _See Public Param_
	* `level` _See Public Param_
* `jstring` 键值对 🧲
```json
{
    "number": #int,
    "type": "Marker Line",
    "propertiesOffset": #double,
    "markerProperties": {#markerPattern},
    "template": {#templatePattern},
    "lineCaps": #lineCaps,
    "lineJoins": #lineJoins
}
```


### `int decodeLineCaps(char **cursor, std::string &jstring, int level)`
* 功能 ⚙️

此函数用于解码Line Caps。
* 输入 📥
	* `cursor`  _See Public Param_
	* `jstring` _See Public Param_
	* `level` _See Public Param_
* 输出 📤
	* 整型数`int`：Line Caps的代表代码
		* `0`: Butt;
		* `1`: Round;
		* `2`: Square.


### `int decodeLineJoins(char **cursor, std::string &jstring, int level)`
* 功能 ⚙️
此函数用于解码Line Joins。
* 输入 📥
	* `cursor`  _See Public Param_
	* `jstring` _See Public Param_
	* `level` _See Public Param_
* 输出 📤
	* 整型数`int`：Line Joins的代表代码
		* `0`: Miter;
		* `1`: Round;
		* `2`: Bevel.


### `int decodeLineStyle(char **cursor, std::string &jstring, int level)`
* 功能 ⚙️

此函数用于解码Line Style，用于描述线的构成，比如是实线抑或是点虚线。
* 输入 📥
	* `cursor`  _See Public Param_
	* `jstring` _See Public Param_
	* `level` _See Public Param_
* 输出 📤
	* 整型数`int`：Line Style的代表代码
		* `0`: Solid;
		* `1`: Dash;
		* `2`: Dotted;
		* `3`: Dash-dot;
		* `4`: Dash-dot-dot;
		* `5`: Null.



### `void decodeTemplate(char **cursor, std::string &jstring, int level, int type)`
* 功能 ⚙️

此函数用于解码Template。
* 输入 📥
	* `cursor`  _See Public Param_
	* `jstring` _See Public Param_
	* `level` _See Public Param_
	* `type`：整型数`int`，解码的类型：
		* `0`：Line Pattern为hash或cartographical；
		* `1`：Line Pattern为marker。
* `jstring` 键值对 🧲
```json
"template": {
    "interval": #double,
    "linePatternFeature": [
        {
            "patternLength": #int,
            "gepLength": #int
        },
        ...
    ]
}
```
