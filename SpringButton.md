# 弹簧按钮（SpringButton）

在 Demo 左侧选择 **按钮控件** 试用。

![弹簧按钮 演示画面](images/spring-button.png)

同一个按钮的默认、按下缩小和松手回弹三种画面。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:SpringButton Content="保存" Command="{Binding SaveCommand}" />
```

## 属性与交互

沿用 WPF `Button` 的 `Content`、`Click`、`Command` 和 `CommandParameter`。鼠标悬停会提亮按钮并显示手形光标。按住鼠标或聚焦后按住空格，按钮画面缩到 96%；松开后回弹到约 103.5%，再恢复原寸。点击区域保持稳定。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
