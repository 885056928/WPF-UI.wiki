# 拖拽上传（FileUpload）

在 Demo 左侧选择 **拖拽上传** 试用。

![拖拽上传 演示画面](images/file-upload.png)

虚线框内显示文件限制，下方每个文件都有缩略图、状态、进度和移除入口。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:FileUpload AllowedExtensions=".jpg;.jpeg;.png"
                     MaxFileSizeBytes="10485760"
                     UploadFileAsync="{Binding UploadFileAsync}" />
```

## 属性与交互

| 成员 | 用法 |
| --- | --- |
| `AllowedExtensions` | 用分号或逗号分隔扩展名。默认支持 JPG、JPEG、PNG。 |
| `MaxFileSizeBytes` | 单文件上限，默认 10 × 1024 × 1024 字节。 |
| `UploadFileAsync` | 业务上传回调，类型为 `FileUploadHandler`。 |
| `Files` | 只读可观察集合，包含进度、状态、缩略图和失败信息。 |
| `AddFilesAsync(paths)` | 可在界面线程传入路径列表，沿用界面入口的校验。 |

拖入文件或点击虚线框多选文件。图片能解码时会显示缩略图，移除正在上传的条目会请求取消。处理上传时，在回调完成前使用传入的只读流，控件负责释放。进度以 0–100 报告，取消令牌应交给实际传输操作。下面是与 Demo 类似的本地读取示例，可将 `UploadFileAsync` 替换成业务传输回调。

```csharp
using System;
using System.IO;
using System.Threading;
using System.Threading.Tasks;
using WpfControls.Controls;

public FileUploadHandler UploadFileAsync { get; } = ReadFileAsync;

private static async Task ReadFileAsync(
    FileUploadItem file, Stream content, IProgress<int> progress, CancellationToken token)
{
    var buffer = new byte[64 * 1024];
    long total = 0;
    int bytesRead;
    while ((bytesRead = await content.ReadAsync(buffer.AsMemory(), token)) > 0)
    {
        total += bytesRead;
        progress.Report((int)(100.0 * total / file.SizeBytes));
    }
}
```

Demo 读取本地文件来展示进度。实际服务器地址、认证和传输由接入项目提供。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
