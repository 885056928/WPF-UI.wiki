# 仪表盘（Gauge）

在 Demo 左侧选择 **仪表盘**，拖动滑块可查看设备负载读数和指针位置。

![仪表盘演示画面，设备负载为 68%](images/gauge.png)

## XAML 用法

按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `UI` 命名空间前缀，再将 `Value` 绑定到要显示的数值。

```xml
<UI:Gauge Minimum="0" Maximum="100"
          Value="{Binding DeviceLoad, Mode=OneWay}" Unit="%" />
```

## 属性与交互

| 属性 | 用法 |
| --- | --- |
| `Minimum` | 表盘起始值，默认 0。 |
| `Maximum` | 表盘结束值，默认 100。 |
| `Value` | 当前数值，超出区间时限制在最近的端点。读数最多显示两位小数。 |
| `Unit` | 读数下方的可选单位，如 `%` 或 `°C`。 |

数据变化后，读数即时更新，指针用 240 毫秒缓出动画转向目标刻度。连续更新时，下一段动画从指针当前的位置继续。范围变化时，指针按新的范围重新定位。起始值与结束值相等时，指针停在起点。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
