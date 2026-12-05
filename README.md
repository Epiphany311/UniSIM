<div align="center">

<img src="docs/brand-logo.png" width="96" alt="UniSIM Logo">

# UniSIM

**在所有安卓手机上显示中国移动、中国联通、中国电信、中国广电的流量余量与话费余额。**

[![release](https://img.shields.io/github/v/release/Epiphany311/UniSIM?color=2B57C9&label=release)](https://github.com/Epiphany311/UniSIM/releases/latest)
[![platform](https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white)](#-支持范围)
[![framework](https://img.shields.io/badge/LSPosed-8A2BE2)](#-安装)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

## 🎯 它解决什么

系统控制中心 / 手机管家的移动数据卡片往往只显示「已用多少」，想知道还剩多少、话费还有多少，得再打开运营商 App 查一遍。

UniSIM 读取运营商 App 的余量查询结果，把**通用流量剩余**、**定向 / 省内流量**和**话费余额**补进系统卡片与本机页面，并跟随系统统计的用量自动扣减；多卡环境按 SIM 分别识别，不会把副卡的数混到主卡上。

> 通用安卓版：运营商流量 / 话费读取以无障碍为主通道，系统级 Hook 按 ROM / 包名自动探测挂载；留言板与历史项目共用后端、互通。

## 📋 支持范围

- **运营商**：中国移动、中国联通、中国电信、中国广电
- **系统**：Android 10 及以上
- **形态**：单一通用版，覆盖各品牌安卓机型；厂商定制 Hook 按 ROM / 包名自动探测，无需手动选品牌

## 🚀 安装

1. 到 [Releases](https://github.com/Epiphany311/UniSIM/releases/latest) 下载 `.apk` 直接安装（覆盖安装即可）。
2. 在 LSPosed（或兼容框架）启用模块，按页面提示勾选对应作用域。
3. 开启无障碍服务「UniSIM 余量读取」，打开运营商 App 进到余量查询页触发一次读取。
4. 受系统后台策略限制时，手动读取为保底方案。

> 同时提供 KernelSU 模块包（`*-ksu-*.zip`）；标准 APK 安装即可使用，模块包用于需要系统分区挂载的场景。

## ✨ 功能一览

**核心取数**

- 四网余量与话费读取，双卡按 SIM 分别识别展示
- 跟随系统用量自动扣减；固定流量模式校正套餐总额
- 定向 / 省内流量独立展示，读不到时整格自动隐藏
- 每日 20:00 校准提醒（独立开关）；手动数额校正兜底

**界面与附加**

- 主题跟随系统 / 浅色 / 深色，Material 风格多标签页面
- 留言板：登录 / 匿名发言、回复、附图、归属地与来源端
- 配置备份、恢复与重置；关于页每日一句
- 内置：检查更新、仓库跳转、无障碍快捷跳转

## ❓ 常见问题

<details>
<summary><b>需要 root 吗？</b></summary>

系统级 Hook 需要一个能加载 LSPosed 的 root 环境（Magisk / KernelSU / APatch 均可）；不要求常驻永久 root，临时 root、用完关闭也能跑。无障碍读屏通道不依赖 Hook。
</details>

<details>
<summary><b>会把我的话费数据上传吗？</b></summary>

不会。余量、话费只存本机快照，模块不上传任何用量数据；留言板是独立可选功能，仅在你主动发帖时联网。
</details>

<details>
<summary><b>为什么有时候数字不刷新？</b></summary>

自动刷新受系统省电与后台启动限制，可能被系统掐断。把模块与运营商 App 设为「不受电池限制」可明显改善，手动读取是保底路径。
</details>

<details>
<summary><b>支持双卡 / 副卡吗？</b></summary>

支持，按 SIM 分别读取与展示。部分机型副卡余量取决于运营商 App 是否提供该卡查询入口。
</details>

## 💬 反馈

- Bug 与功能建议：[Issues](https://github.com/Epiphany311/UniSIM/issues)
- 下载与版本历史：[Releases](https://github.com/Epiphany311/UniSIM/releases/latest)

## 📄 关于本项目

基于 [Lw5959/hyper-china-mobile-usage](https://github.com/Lw5959/hyper-china-mobile-usage) 二次开发，已获原作者许可；上游版权归原作者所有，本项目新增与修改部分采用 [MIT](LICENSE) 许可。

自动定时刷新受系统省电与后台策略影响，不保证完全稳定；本项目仅供技术学习交流，使用风险由使用者自行承担。

## 🛠 本地构建

JDK 17+、Android SDK Platform 36、Build Tools 37.0.0。

```sh
export ANDROID_SDK_ROOT=/path/to/android-sdk
./scripts/test.sh
./scripts/build.sh unisim
```

产物在 `dist/`：KSU 模块 ZIP 与可直接安装的 APK 各一份。
