# 勾选框（AnimatedCheckBox）

在 Demo 左侧选择 **按钮控件** 试用。

![勾选框 演示画面](images/animated-checkbox.png)

未选中、描边途中和选中三种画面，选中底色会保留至擦除动画结束。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:AnimatedCheckBox Content="启用通知"
                           IsChecked="{Binding NotificationsEnabled}" />
```

## 属性与交互

沿用原生 `CheckBox` 的 `IsChecked` 双向绑定和鼠标、空格键操作。选中时，对勾用约 200 毫秒从左下侧经折点画向右上方。取消选中时沿原路擦回，擦完后才恢复空框。途中再次切换会从当前笔画位置继续。

需要三态时，设置 `IsThreeState="True"` 并绑定可空布尔值。不确定状态显示横线。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
