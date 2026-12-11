# 搜索框（SearchBox）

在 Demo 左侧选择 **输入控件** 试用。

![搜索框 演示画面](images/search-box.png)

输入 an 后出现补全列表，命中片段以绿色粗体显示。右侧 × 清空搜索。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:SearchBox Label="搜索城市"
                    Text="{Binding Query, UpdateSourceTrigger=PropertyChanged}"
                    SuggestionsSource="{Binding Cities}" />
```

## 属性与交互

把 `SuggestionsSource` 绑定到 `IEnumerable<string>`，例如 `ObservableCollection<string>`。候选项按包含关系匹配，英文忽略大小写，命中的片段用绿色粗体标出。

- 用鼠标点击候选项，或用方向键选择后按 Enter，将选项填入 `Text`。
- 按 Esc 收起列表并保留输入。输入没有匹配时，仍可保留自定义文字。
- 点右侧 **×** 清空文本、关闭补全并保持输入焦点。空白或只读时隐藏清空按钮。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
