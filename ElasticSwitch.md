# 弹性开关（ElasticSwitch）

在 Demo 左侧选择 **按钮控件** 试用。

![弹性开关 演示画面](images/elastic-switch.png)

关闭、切换中的胶囊形和开启状态。滑钮到达另一端后恢复圆形。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:ElasticSwitch IsChecked="{Binding NotificationsEnabled}"
                        AutomationProperties.Name="启用通知" />
```

## 属性与交互

默认关闭。点击或聚焦后按空格可切换。`IsChecked` 支持双向绑定，也可使用原生 `ToggleButton` 的 `Click` 和 `Command`。

滑钮移动时会横向拉长成胶囊形，在终点附近恢复圆形并轻微回弹。快速再次切换时，动画从正在显示的滑钮位置继续。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
