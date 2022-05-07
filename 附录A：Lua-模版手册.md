# 附录A：Lua 模版手册

Lua 模版的编写在[模版管理器](./09.-%E5%AF%BC%E5%87%BA%E6%A0%87%E6%B3%A8%EF%BC%9A%E6%A8%A1%E7%89%88%E7%AE%A1%E7%90%86%E5%99%A8)一章中已经写得很详细了。本章内容主要用于补充一些特殊的用法。


## 生成器的返回值

生成器除了返回 UTF-8 编码的文本用于复制和导出以外，还可以返回多个字符串以进行其他动作。像这样：

```lua
local generator = function (image, content, action)
    if action == "preview" then
        return "markdown", "双击此处验证标注数据"
    end
    return "prompt", "不支持的动作"
end
```

返回的第一个字符串将用于判断动作类型，支持的值有：

- `markdown`：以 Markdown 渲染第二个字符串用于预览。
- `prompt`：弹出提示，以第二、第三个字符串分别作为其标题和内容。
- `document`：打开图像文稿，以第二个字符串作为路径打开新图像文稿。
- `comparison`：图像比较，以第二个字符串作为路径打开图像（不会作为文稿打开），并与当前图像文稿进行比较。

上述动作只有在**模版管理器**中双击，或者从菜单中选择复制和导出时才能生效。


## 全局变量表

Lua 中有一个全局变量表，称为 `_G`。JSTColorPicker 会向该表中植入一些字符串变量，用于模版执行环境的判断。目前支持的值有：

- `_G['platformVersion']`：JSTColorPicker 的版本号，如 `2.12`。
- `_G['applicationSupportDirectory']`：JSTColorPicker 的应用程序支持路径。用于存放 JSTColorPicker 的模版、标签定义等相关文件。
- `_G['self']`：当前 Lua 文件的路径。

