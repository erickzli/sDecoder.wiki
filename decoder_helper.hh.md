# decoder_helper.hh
### `int hexValidation(char **cursor, std::string hexStr, bool rewind)`
* 功能 ⚙️

此函数可以帮助阁下验证从当前位置开始之某一段长度的数据块是否与`hexStr`中提供的“十六进制字符串”一致。比较的字节数量为`hexStr`的一半，因为在十六进制中，两位数表示一个字节。
* 输入 📥
	* `cursor`  _See Public Param_；
	* `hexStr` ：字符串`std::string`，乃是阁下提供的用于验证的字符串（见注意）；
	* `rewind`：布尔值`bool`，决定在比较完成后`cursor`是否要回到执行此函数前之位置。
* 输出 📤
	* 整型数`int`
		* `0`：表示现在数据块的信息与`hexStr`提供的一致；
		* `1`：表示现在数据块的信息与`hexStr`提供的不一致；
		* `-1`：表示`hexStr`中提供的字符串不合法（见注意）。
* 注意 ⚠️

`hexStr`应该为“合法”的“十六进制字符串”，如果出现以下情况表明`hexStr`不合法：
	1. 字符串中出现了非`0`-`9`或`A`-`F`之字符；
	2. 字符串长度不为正偶数。


### `void bytesRewinder(char **cursor, int bytesRewinded)`
* 功能 ⚙️

此函数可以将`cursor`之位置向数据块开头移动（前移）。
* 输入 📥
	* `cursor`  _See Public Param_；
	* `bytesRewinded` ：整型数`int`，表示`cursor`需要向前移动的字节数。
* 注意 ⚠️

`bytesRewinded`应该为正整数，以使`cursor`可以前移，否则函数会出现未定义之结果。



### `void bytesHopper(char **cursor, int bytesHopped)`
* 功能 ⚙️

此函数可以将`cursor`之位置向数据块结尾移动（后移）。
* 输入 📥
	* `cursor`  _See Public Param_；
	* `bytesHopped` ：整型数`int`，表示`cursor`需要向后移动的字节数。
* 注意 ⚠️

`bytesHopped`应该为正整数，以使`cursor`可以后移，否则函数会出现未定义之结果。


### `int getChar(char **cursor)`
* 功能 ⚙️

此函数可以将`cursor`当前指向的字节转换为整型数。
* 输入 📥
	* `cursor`  _See Public Param_
* 输出 📤
	* 整型数`int`

###  `int get16Bits(char **cursor)`
* 功能 ⚙️

此函数可以将`cursor`当前指向的长度为2字节的数据块转换为整型数。
* 输入 📥
	* `cursor`  _See Public Param_
* 输出 📤
	* 整型数`int`


### `int get32Bits(char **cursor)`
* 功能 ⚙️
此函数可以将`cursor`当前指向的长度为4字节的数据块转换为整型数。
* 输入 📥
	* `cursor`  _See Public Param_
* 输出 📤
	* 整型数`int`


### `int get64Bits(char **cursor)`
* 功能 ⚙️

此函数可以将`cursor`当前指向的长度为8字节的数据块转换为整型数。
* 输入 📥
	* `cursor`  _See Public Param_
* 输出 📤
	* 整型数`int`



### `double getDouble(char **cursor)`
* 功能 ⚙️

此函数可以将`cursor`当前指向的长度为8字节的数据块转换为双精度浮点数。
* 输入 📥
	* `cursor`  _See Public Param_
* 输出 📤
	* 双精度浮点数`double`


### `void LOG(std::string msg)`
* 功能 ⚙️

此函数可以将`msg`中的字符串通过`std::clog`打出作为程序的日志。
* 输入 📥
	* `cursor`  _See Public Param_
* 注意 ⚠️

本函数会自动在字符串末尾加上`\n`，阁下毋需自行加换行符。


### `void printHex(char **cursor, int numOfBytes)`
* 功能 ⚙️

此函数可以在修改错误的阶段使用。其可以打出从当前位置开始制定长度的数据块，并且以十六进制字符串的形式展示。
* 输入 📥
	* `cursor`  _See Public Param_
	* `numOfBytes`：阁下希望打出数据块之字节数目
