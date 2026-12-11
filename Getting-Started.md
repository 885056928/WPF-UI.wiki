# 快速开始

## 引用控件库

在 Windows 上使用支持 `net10.0-windows` 的 SDK。在自己的 WPF 解决方案中添加对 `WPF-UI/WPF-UI.csproj` 的项目引用，或引用生成的 `WPF-UI.dll`。然后在使用控件的窗口或用户控件根元素加入命名空间。

```xml
xmlns:controls="clr-namespace:WpfControls.Controls;assembly=WPF-UI"
```

各控件页面中的 XAML 片段都使用此前缀。绑定示例假定窗口或页面的 `DataContext` 已设置为对应的 ViewModel。

## 运行 Demo

```powershell
dotnet build .\WPF-UI.sln
dotnet run --project .\WPF-UI.Demo\WPF-UI.Demo.csproj
```

![WPF-UI Demo 的左侧导航和输入控件页](images/demo-overview.png)

用左侧菜单切换控件。左下角可选择明亮、工业灰或暗夜，以及简体中文或 English。Demo 会在下次启动恢复上次选择。

## 在自己的项目里切换主题和语言

将两个资源字典添加到窗口或应用资源。下面的代码可以放在窗口的初始化阶段，保留字典实例即可在运行时切换。

```csharp
using WpfControls.Localization;
using WpfControls.Theming;

var themeResources = new WpfUiThemeDictionary { Theme = WpfUiTheme.Night };
var languageResources = new WpfUiLanguageDictionary { Language = WpfUiLanguage.SimplifiedChinese };
Resources.MergedDictionaries.Add(themeResources);
Resources.MergedDictionaries.Add(languageResources);
SetResourceReference(LanguageProperty, WpfUiLanguageDictionary.LanguageKey);
```

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
