# 日期时间选择器（DateTimePicker）

在 Demo 左侧选择 **日期选择器** 试用。

![日期时间选择器 演示画面](images/date-time-picker.png)

选择一天后，下方可分别设置小时、分钟和秒，再点确定。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:DateTimePicker SelectedDateTime="{Binding AppointmentTime}" />
```

## 属性与交互

将 `AppointmentTime` 定义为 `DateTime?`。展开控件后，点击日历选择日期，再设置时、分、秒。点击 **确定** 写回 `SelectedDateTime`，点击 **取消** 保留原值。将该属性设为 `null` 可清空。

结果表示输入的本地钟面日期和时间，`DateTime.Kind` 为 `Unspecified`。应用需要时区换算时，可在读取后用业务时区转换。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
