# 密码输入框（FloatingLabelPasswordBox）

在 Demo 左侧选择 **输入控件** 试用。

![密码输入框 演示画面](images/floating-label-passwordbox.png)

上方为遮挡状态，下方为点按眼睛后显示的演示文本。

## XAML 用法

先按 [快速开始](https://github.com/885056928/WPF-UI/wiki/Getting-Started) 声明 `controls` 命名空间。

```xml
<controls:FloatingLabelPasswordBox x:Name="PasswordField"
                                   Label="密码"
                                   PasswordChanged="OnPasswordChanged" />
```

## 属性与交互

| 成员 | 用法 |
| --- | --- |
| `Label` | 输入框标签。 |
| `Password` | 读取或设置密码的 CLR 属性，读取会创建明文字符串。 |
| `SecurePassword` | 返回密码的 `SecureString` 副本，调用方负责释放。 |
| `PasswordChanged` | 输入内容变化事件。 |
| `HasPassword` / `IsPasswordVisible` | 只读状态，可用于界面绑定。 |

点击右侧眼睛切换遮挡。需要读取时，在调用位置使用 `using var password = PasswordField.SecurePassword;`。示例中的 `OnPasswordChanged` 可用来更新提交按钮的状态。

[返回控件目录](https://github.com/885056928/WPF-UI/wiki/Home)
