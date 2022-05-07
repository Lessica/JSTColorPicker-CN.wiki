# 附录C：命令行工具

JSTColorPicker 提供了一些额外的命令行工具可供使用，以便于你在其他技术栈中实现对 JSTColorPicker 图像文稿的读取。在使用这些工具之前，你需要将 `/Applications/JSTColorPicker.app/Contents/MacOS` 添加到你终端的环境变量 `PATH` 当中。如果你是一名开发者，你应当知晓该如何做。但是，以防万一，这里提供了一些可供参考的文稿链接：

- [在 Mac 上的“终端”中使用环境变量 - Apple 支持 (中国)](https://support.apple.com/zh-cn/guide/terminal/apd382cc5fa-4f58-4449-b20a-41c53c006f8f/mac)
- [在 Mac 上打开或退出“终端” - Apple 支持 (中国)](https://support.apple.com/zh-cn/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/2.12/mac/11.0)

> 🌟 小贴士
> 
> App Store 版本的 JSTColorPicker 由于沙盒限制，无法提供可独立运行的命令行工具。但是，你可以从 Paddle 版本的 `JSTColorPicker.app/Contents/MacOS` 中提取出这些命令行工具来使用。
> 
> 请注意，虽然这些命令行工具并未验证你的 JSTColorPicker 订阅，但是它们仍然受到订阅期限的保护，**请尊重我们的劳动成果，不要随意将它们分发给他人使用**。


## 读取图像文稿：pixelexif

`pixelexif` 可以用于读取 JPEG/PNG 图像文稿的元信息，包括 JSTColorPicker 的私有标注数据。你可以用 `pixelexif` 工具将图像文稿内的标注数据转换为可以被其他编程语言读取的 `JSON` 格式。如：`pixelexif contents --jsonify input.jpeg`。

```txt
OVERVIEW: A wrapping executable for CoreGraphic to provide a JPEG/PNG metadata
extraction on macOS.

USAGE: pixelexif <subcommand>

OPTIONS:
  --version               Show the version.
  -h, --help              Show help information.

SUBCOMMANDS:
  enteries                read and print exif dictionary of specific image in a
                          human-readable format
  contents                parse JSTColorPicker metadata from exif dictionary of
                          specific image in a human-readable format

  See 'pixelexif help <subcommand>' for detailed help.
```


## 图像比较工具：pixelmatch

`pixelmatch` 可以用于比较两张相同尺寸的图像文稿。其功能与[图像比较](./12.-%E5%9B%BE%E5%83%8F%E6%AF%94%E8%BE%83)完全一致。

```txt
OVERVIEW: Compute difference between two images with the same dimension pixel
by pixel.

USAGE: pixelmatch <path-of-image-1> <path-of-image-2> <output> [--threshold <threshold>] [--alpha <alpha>] [--skip-aa] [--aa-color <aa-color>] [--diff-mask] [--diff-color <diff-color>] [--maximum-thread-count <maximum-thread-count>] [--verbose]

ARGUMENTS:
  <path-of-image-1>       path of the first image to compute difference
  <path-of-image-2>       path of the second image to compute difference
  <output>                path of the output image

OPTIONS:
  --threshold <threshold> matching threshold (0 to 1); smaller is more
                          sensitive (default: 0.0)
  --alpha <alpha>         opacity of original image in diff ouput (default: 0.5)
  --skip-aa               whether to skip anti-aliasing detection
  --aa-color <aa-color>   HEX color of anti-aliased pixels in diff output
                          (default: #ffff00)
  --diff-mask             draw the diff over a transparent background (a mask)
  --diff-color <diff-color>
                          HEX color of different pixels in diff output
                          (default: #ff0000)
  -j, --maximum-thread-count <maximum-thread-count>
                          maximum concurrent jobs count (default: 56)
  -v, --verbose           enable verbose logging
  --version               Show the version.
  -h, --help              Show help information.
```

