# 浮动标签输入框（FloatingLabelTextBox）

在 Demo 左侧选择 **输入控件** 试用。

![浮动标签输入框 演示画面](images/floating-label-textbox.png)

空白验证码输入框的标签留在框内，填写手机号后标签浮到上边框。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:FloatingLabelTextBox Label="手机号"
                               Text="{Binding Phone, UpdateSourceTrigger=PropertyChanged}" />
```

## 属性与交互

| 属性 | 用法 |
| --- | --- |
| `Label` | 字段名称，支持绑定。留空时收起标签区域。 |
| `Text` | 原生 `TextBox.Text`，可绑定到字符串属性。 |
| `IsReadOnly` | 沿用原生文本框，设为 `True` 时允许查看文本。 |

空白且失焦时，标签显示在框内。聚焦或有内容时，标签缩小并移到上边框。清空后，标签会在失焦时返回框内。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
