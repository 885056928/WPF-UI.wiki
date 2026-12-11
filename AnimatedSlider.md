# 滑块（AnimatedSlider）

在 Demo 左侧选择 **输入控件** 试用。

![滑块 演示画面](images/animated-slider.png)

滑钮上方是数值气泡，下方显示 0 到 100 的刻度，当前刻度为绿色。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:AnimatedSlider Minimum="0" Maximum="100"
                         TickFrequency="10" SmallChange="10" LargeChange="20"
                         Value="{Binding Volume}" />
```

## 属性与交互

| 属性 | 用法 |
| --- | --- |
| `Minimum` / `Maximum` / `Value` | 设置范围并读写数值。`Value` 支持双向绑定。 |
| `TickFrequency` / `Ticks` | 设置等间隔刻度，或提供自定义刻度值。 |
| `IsSnapToTickEnabled` | 默认开启。按住滑钮时可停在刻度之间，松手后吸附到最近刻度。 |
| `Orientation` / `IsDirectionReversed` | 设置方向及是否反向。 |

按住滑钮停在 23.26 时可以继续停在该位置，松手后才移到 20。点击轨道会以最近刻度为目标。填充长度、滑钮和气泡数值使用同一个 120 毫秒缓出动画，绿色高亮跟随滑钮最近的可见刻度。方向键可调整数值。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
