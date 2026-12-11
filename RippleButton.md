# 波纹按钮（RippleButton）

在 Demo 左侧选择 **按钮控件** 试用。

![波纹按钮 演示画面](images/ripple-button.png)

按下位置靠左时从左侧扩散，靠右时从右侧扩散，波纹沿圆角边界裁剪。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:RippleButton Content="提交" Command="{Binding SubmitCommand}" />
```

## 属性与交互

鼠标左键按下时，以实际落点为圆心绘制波纹。波纹会在圆角边界内扩散、淡出。连续点击时，每次波纹独立播放。原生 `Click` 和 `Command` 保持正常，可用键盘操作按钮。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
