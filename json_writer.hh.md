# json_writer
### `void write_to_json(std::string &jstring, std::string key, std::string value, int level)`
* 功能 ⚙️

此函数被用于写解码结果入`jstring`。
* 输入 📥
	* `jstring` _See Public Param_
	* `key`：字符串`std::string`
	* `value`：字符串`std::string`
	* `level` _See Public Param_
* 提示 💡

由于`json_comma_remover`这个函数的存在，建议阁下永远在键值对的末尾加上逗号。在完成`jstring`的编写后统一用`remover`去除多余逗号。
* 注意 ⚠️

如果`jstring`中的`value`是字符串，则在`value`中，必须要在内容前后加入`\”`。而且，阁下应该在末尾加入`,`，防止JSON文件格式出错。比如，如果阁下希望在`jstring`中写入
```json
"key": "some values",
```
则`value`必须为`\”some values\”,`。注意在字符串中包含了引用号及结尾之逗号。



### `std::string json_comma_remover(std::string &jstring)`
* 功能 ⚙️

此函数可以移除传入的`jstring`中多余的逗号。
* 输入 📥
	* `jstring` _See Public Param_
* 输出 📤
	* 移除多余逗号后的`jstring`。
* 提示 💡

本函数的意义在于简化程序中对于是否应该在键值对的末尾加上逗号的决定。
* 注意 ⚠️

本函数只能移除多余逗号，而不能补足缺失之逗号。

