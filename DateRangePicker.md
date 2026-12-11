# 日期范围选择器（DateRangePicker）

在 Demo 左侧选择 **日期选择器** 试用。

![日期范围选择器 演示画面](images/date-range-picker.png)

并排展示相邻月份，深绿色端点和浅绿色中间日期表示已选的跨月范围。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:DateRangePicker SelectedRange="{Binding BookingRange}" />
```

## 属性与交互

ViewModel 的 `BookingRange` 使用 `DateRange?`。可用 `new DateRange(new DateTime(2026, 11, 27), new DateTime(2026, 12, 3))` 设置初始范围。读取 `StartDate` 和 `EndDate` 取得包含首尾的日期，范围会按日期排序。

1. 展开后点一个日期作为起点。
2. 移动鼠标查看浅绿色预览，点第二个日期确认。连续点同一天可得到单日范围。
3. 用最左侧的上一月或最右侧的下一月一起翻动两个月。关闭尚未选完的日历时保留上次结果。

`SelectedRange` 支持双向绑定，设为 `null` 可清空。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
