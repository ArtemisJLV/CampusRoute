# iPhone 运动数据与同济体锻兼容性

[返回首页](../README.md) · [iPhone 安装说明](iphone.md)

核查日期：2026 年 12 月 1 日。适用版本：CampusRoute 1.2.1，pymobiledevice3 11.36.0。

## 同济体锻的公开说明

同济大学体育部于 2026 年 4 月发布的[手机权限设置说明](https://sports.tongji.edu.cn/jwjx/tjtysdsjqxszsm.htm)明确将步数监测用于辅助考核，并要求 iPhone 开启微信读取健康步数的权限。官方给出的路径为：

**设置 → 隐私 → 健康 → 微信 → 开启步数**

系统版本可能影响设置路径。官方说明建议保持微信为最新版本；授权后真实运动数据仍异常时，通过“同济大学移动门户”小程序的“意见反馈”提交情况，需要处理异常记录时在反馈中注明。

这份说明没有公开海拔阈值、步频计算方式、轨迹判定算法、完整上传字段或数据导入接口。它能够确认步数参与考核，无法确认某条异常记录由哪个字段触发。“步数、海拔、轨迹等异常”属于合并提示，不能直接据此确定单项原因。

## 当前 iPhone 连接能够写入什么

| 数据 | 当前支持情况 |
| --- | --- |
| 经纬度 | 通过开发者定位服务写入 |
| 海拔、定位精度 | 当前连接接口没有对应参数 |
| 速度、方向 | 当前连接接口没有对应参数；应用是否根据相邻定位点自行计算，需要单独验证 |
| 步数、步频 | 当前连接没有写入健康步数或运动传感器数据的通道 |
| 运动距离、时长 | CampusRoute 按路线与运行时间计算；目标应用自行统计 |

项目固定依赖的 [LocationSimulation 源码](https://github.com/doronz88/pymobiledevice3/blob/v11.36.0/pymobiledevice3/services/dvt/instruments/location_simulation.py)提供 `set(latitude, longitude)`，调用 `simulateLocationWithLatitude:longitude:`。向路线文件添加海拔或步频字段，无法扩展这个接口。

pymobiledevice3 的[上游讨论](https://github.com/doronz88/pymobiledevice3/issues/340)也记录了该定位服务的参数限制。接口调用成功只能说明开发者服务完成了相应操作，目标小程序接收的数据及成绩有效性需要分别验证。

步数与步频具有不同含义：步数是累计数量，步频是单位时间内的踏步次数。Apple 的 [CMPedometerData](https://developer.apple.com/documentation/coremotion/cmpedometerdata)将步频表示为每秒步数。修改经纬度不会通过当前连接同步写入这两项运动数据。

## 微信定位字段的范围

腾讯位置服务发布的 [wx.getLocation 说明](https://github.com/TencentLBS/tencentmap-miniprogram-skill/blob/main/references/wx_location_api/wx.getLocation.md)列出了经纬度、速度、高度、位置精度及水平和垂直精度；请求高度需要启用相应选项。

这些字段代表微信接口提供的能力。当前证据没有确认同济体锻实际调用的接口组合、请求选项和上传字段，也没有确认可以通过某组参数保证成绩有效。

## 本地与真机验证

2026 年 12 月 1 日完成以下检查：

- 本地自动测试共 68 项，67 项通过；1 项因本机未安装 ADB 跳过。
- Ruff、源码规范和 Python 依赖完整性检查通过。
- 已连接 iPhone 的开发者模式处于开启状态，开发者定位服务连接成功；运行时接口参数与依赖源码一致。
- 停止模拟定位指令执行完成，随后关闭了开发者服务连接。

真机检查覆盖连接、接口参数和停止指令，没有验证海拔、步数或步频写入，也没有创建或提交同济体锻运动记录。上述结果不代表目标小程序的成绩校验已经通过。

## 发布范围

本次变更补充运动数据能力说明和同济体锻官方资料入口，程序版本保持 1.2.1。海拔、步数和步频写入功能尚未实现，相关目标应用兼容性尚未验证。[发布说明草稿](release-notes.md)按这个范围编写。
