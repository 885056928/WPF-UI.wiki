# 数字滚动标签（RollingNumberLabel）

在 Demo 左侧选择 **数字滚动标签** 试用。

![数字滚动标签 演示画面](images/rolling-number-label.png)

两位小数标签。数字列沿纵向滚动，分隔符保留在原位。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:RollingNumberLabel DecimalValue="{Binding Amount}"
                             DecimalPlaces="2" Width="160" />
```

## 属性与交互

| 属性 | 用法 |
| --- | --- |
| `Value` | 绑定 `long` 整数。 |
| `DecimalValue` | 绑定 `decimal?`，有值时优先使用，清空时回到 `Value`。 |
| `DecimalPlaces` | 固定保留 0–28 位小数，默认 0 位。按位数舍入并补齐尾零。 |

变化的数字列使用 500 毫秒的三次缓出动画，接近目标时减慢，连续更新从当前画面继续。小数点独立显示。小数模式默认右对齐，给控件稳定的布局宽度后，整数位进位或缩减时小数点可保持水平位置。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
