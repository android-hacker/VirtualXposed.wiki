受限于魅族系统的限制，在SD卡中安装的APP无法使用Xposed模块，**因此必须首先在系统中安装好对应的APP和Xposed模块** 然后再克隆到VirtualXposed 中，才能正常使用 VirtualXposed。

## 使用步骤

首先，如果你已经安装过了 VirtualXposed，**请先卸载（或者清除数据)，然后重新安装版本号 0.3.7以上的 VirtualXposed**。（这一步没做后面都是扯淡）

### 安装XposedInstaller

- 第一步，在原始系统中安装XposedInstaller。
- 第二步，在VAExposed中克隆一份原始系统中的XposedInstaller。

安装完XposedInstaller之后，才有能力管理和下载模块；注意：**必须安装XposedInstaller，其它的Xposed模块才有可能生效！**

### 安装对应的APP和Xposed模块

以微信学英语为例：

1. 第一步，在原始系统中安装微信和微信学英语两个APP（注意，Xposed模块和它支持的APP版本必须对应）
2. 第二步，在 VirtualXposed 克隆微信和微信学英语
3. 第三步，在 VirtualXposed 中的XposedInstaller的模块设置中，把微信学英语这个模块勾上；**这一步不做，模块不会加载进而不会生效**

然后就可以正常使用模块的功能了。