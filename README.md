# Classo

一款本地优先的 Android 课程管理工具。支持 Android 8.0 及以上版本。

## 安装与更新

从 [最新版本](https://github.com/fig-tea/Classo/releases/latest) 下载 Classo APK。已安装旧版时，请先在设置里导出完整备份，然后直接覆盖安装。卸载或清除应用数据会移除本机记录。

## 历史版本

从 0.1.10 起保留各版原始安装包。点击版本号查看更新记录和 SHA-256。新版本也可在 [全部发布记录](https://github.com/fig-tea/Classo/releases) 查找。

| 版本 | 类型 | 主要变化 | 下载 |
| --- | --- | --- | --- |
| [0.1.16](https://github.com/fig-tea/Classo/releases/tag/v0.1.16) | 正式版 | 单次调课、调课记录与日程按时间混排 | [Classo APK](https://github.com/fig-tea/Classo/releases/download/v0.1.16/Classo-0.1.16.apk) |
| [0.1.15](https://github.com/fig-tea/Classo/releases/tag/v0.1.15) | 正式版 | 应用内下载进度、实时速度和断线续传 | [Classo APK](https://github.com/fig-tea/Classo/releases/download/v0.1.15/Classo-0.1.15.apk) |
| [0.1.14](https://github.com/fig-tea/Classo/releases/tag/v0.1.14) | 正式版 | 清理缓存、翻页反馈、课程性质识别与绩点关联 | [Classo APK](https://github.com/fig-tea/Classo/releases/download/v0.1.14/Classo-0.1.14.apk) |
| [0.1.13](https://github.com/fig-tea/Classo/releases/tag/v0.1.13) | 正式版 | 下载进度、取消下载与失败重试 | [Classo APK](https://github.com/fig-tea/Classo/releases/download/v0.1.13/Classo-0.1.13.apk) |
| [0.1.12](https://github.com/fig-tea/Classo/releases/tag/v0.1.12) | 正式版 | 更名为 Classo，更新仓库地址，包含 0.1.11 的改进 | [Classo APK](https://github.com/fig-tea/Classo/releases/download/v0.1.12/Classo-0.1.12.apk) |
| [0.1.11](https://github.com/fig-tea/Classo/releases/tag/v0.1.11) | 测试版 | 月视图紧凑显示、考试时间轴、跟随和固定作息 | [ClassDay APK](https://github.com/fig-tea/Classo/releases/download/v0.1.11/ClassDay-0.1.11.apk) |
| [0.1.10](https://github.com/fig-tea/Classo/releases/tag/v0.1.10) | 正式版 | 设置页增加手动检查更新 | [ClassDay APK](https://github.com/fig-tea/Classo/releases/download/v0.1.10/ClassDay-0.1.10.apk) |

旧版若无法自动更新，请先导出完整备份，再直接覆盖安装最新版。历史 APK 供留存和测试，Android 通常不允许直接降级。请勿为降级而卸载未备份的应用。

## 使用

1. 在学期设置里指定起止日期，配置学校作息表。
2. 导入课表，核对周次、节次和教室。每条排课都可以跟随学期默认作息或单独指定作息表。
3. 左右滑动时间轴或月视图切换日期或月份。课程条和时间轴共用课程标签颜色。
4. 在课程档案里管理考核方式、成绩组成、备注和考试安排。

## 数据与网络

课程资料保存在设备上。换机前请导出 JSON 备份。在「设置 → 更新设置」中可以关闭自动检查。更新检查访问 GitHub 正式版发布信息，不发送课程数据。安装更新需要用户确认。应用仅清理自身下载的临时安装包。

旧版 Syllo 用户可将更新源改为 fig-tea/Classo，或直接覆盖安装 Classo。
