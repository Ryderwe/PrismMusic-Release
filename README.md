<div align="center">

[简体中文](README.md) · [English](README_EN.md)

# 棱镜音乐 · PrismMusic

一款面向 Android 的本地与私有音乐库播放器。

把散落在手机、NAS 和自建音乐服务中的歌曲，整理进一个好看、顺手、可自由定制的音乐空间。

[![Latest Release](https://img.shields.io/github/v/release/Ryderwe/PrismMusic-Release?display_name=tag&style=for-the-badge&color=5B78FF)](https://github.com/Ryderwe/PrismMusic-Release/releases/latest)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Ryderwe/PrismMusic-Release/releases/latest)
[![Total Release Downloads](https://img.shields.io/github/downloads/Ryderwe/PrismMusic-Release/total?style=for-the-badge&color=F08AA8&label=Total%20Release%20Downloads)](https://github.com/Ryderwe/PrismMusic-Release/releases)
![Repository Views](https://visitor-badge.laobi.icu/badge?page_id=Ryderwe.PrismMusic-Release&left_text=Repository%20Views&left_color=%235B78FF&right_color=%23F08AA8)

### [下载最新版本 APK](https://github.com/Ryderwe/PrismMusic-Release/releases/latest)

本仓库仅用于介绍棱镜音乐并发布官方安装包，不包含应用源代码。

</div>

---

## 关于棱镜音乐

棱镜音乐是一款以个人音乐库为中心的 Android 播放器。它既能管理手机中的本地音乐，也能连接 WebDAV、Jellyfin、Emby、Navidrome 和 SMB 等私有音乐源，在同一套界面中完成浏览、搜索、收藏、播放与整理。

它不仅关注“能不能播放”，也在意日常使用中的观感与细节：多套播放界面、沉浸式封面背景、逐字歌词、播放可视化、主题与字体定制、听歌统计，以及可重排的播放队列，都可以根据自己的习惯进行调整。

## 功能亮点

### 本地音乐库

- 扫描手机音乐，并按歌曲、专辑、艺术家、流派和文件夹分类浏览。
- 支持搜索、收藏夹、播放历史、最常播放、最近添加和每日推荐。
- 支持自建歌单，以及歌曲、专辑和艺术家详情页。
- 提供文件夹授权、扫描过滤、隐藏项目和重复歌曲清理等曲库工具。
- 支持常见音频格式，并包含 APE、WavPack、DSF、DFF 等特殊格式的识别与播放处理。

### 私有音乐源

- 支持 WebDAV，可连接坚果云、Nextcloud、Alist 等兼容服务。
- 支持百度网盘直连。
- 支持 Jellyfin、Emby、Navidrome（Subsonic / OpenSubsonic）音乐服务器。
- 支持 SMB 局域网文件共享。
- 远程歌曲支持浏览、搜索和播放；WebDAV 还支持文件夹收藏、歌曲收藏与独立歌单。
- WebDAV 播放支持边缓冲边播放、强制刷新和远程内嵌元数据读取。

> 棱镜音乐不会附带任何第三方音乐资源。远程音乐源需要由用户自行部署、授权并确保拥有相应内容的使用权。

### 多套播放界面

- 经典、留声机、Apple Music 风格、封面沉浸、声波核、海报歌词及 DIY 等播放布局。
- 支持封面取色、模糊背景、动态背景、圆形或圆角封面等视觉效果。
- 支持普通进度条、波形进度条和多种音频可视化效果。
- 横屏与大屏布局会根据可用空间自动调整。

### 歌词体验

- 支持内嵌歌词和外置歌词，并可配置读取优先级。
- 支持行级同步、逐字歌词、卡拉 OK 扫光效果和点击歌词跳转进度。
- 支持翻译与罗马音同时显示，可单独调整字号、对齐、间距、颜色和字体。
- 支持桌面悬浮歌词，以及蓝牙、车机和状态栏歌词输出。
- 可选择歌词制作海报，保存喜欢的歌词片段。

### 播放与音效

- 播放队列支持定位当前歌曲、排序、重排和移除。
- 支持顺序、随机、列表循环和单曲循环等播放方式。
- 支持无缝播放、切歌转场、跳过前后奏、播放倍速和睡眠定时器。
- 内置均衡器、Preamp、混响与 ReplayGain 响度控制。
- 支持后台播放、媒体通知、锁屏控制、耳机线控与蓝牙媒体控制。

### 外观与个性化

- 支持浅色、深色和跟随系统，可从封面提取主题色。
- 可调整液态玻璃、模糊、折射、表面透明度和全局背景。
- 支持导入自定义字体、切换桌面图标，并调整底栏与迷你播放器样式。
- 主题配置支持导入、导出与重置，方便备份或迁移自己的搭配。
- 界面支持简体中文、繁體中文、English、日本語和한국어。

### 听歌统计与工具

- 统计累计时长、播放次数、歌曲数、专辑数、艺术家数与活跃天数。
- 提供近 7 天、30 天、90 天和 1 年的听歌热力图与排行。
- 可查看热门歌曲、专辑和艺术家，并备份听歌统计数据。
- 内置更新检查、诊断包导出和日志查看，便于排查问题。

## 界面预览

### 音乐库与私有音乐源

<table>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/01-home.jpg" width="230" alt="棱镜音乐首页"><br><sub>首页 · 常用入口与曲库概览</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/02-search.jpg" width="230" alt="搜索界面"><br><sub>搜索 · 快速查找内容</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/03-song-library.jpg" width="230" alt="歌曲主页"><br><sub>歌曲 · 管理本地音乐</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/04-albums.jpg" width="230" alt="专辑界面"><br><sub>专辑 · 网格化浏览唱片</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/05-album-detail.jpg" width="230" alt="专辑详情"><br><sub>专辑详情 · 信息与曲目</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/06-artists.jpg" width="230" alt="艺术家界面"><br><sub>艺术家 · 按创作者整理</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/07-playlists.jpg" width="230" alt="歌单界面"><br><sub>歌单 · 自定义播放集合</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/08-history.jpg" width="230" alt="历史播放"><br><sub>历史播放 · 找回听过的歌曲</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/09-music-sources.jpg" width="230" alt="多种私有音乐源支持"><br><sub>WebDAV、Jellyfin、Emby、Navidrome、SMB</sub></td>
  </tr>
</table>

### 播放、歌词与可视化

<table>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/10-classic-player.jpg" width="230" alt="经典播放界面"><br><sub>经典播放界面</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/11-classic-lyrics.jpg" width="230" alt="经典歌词页"><br><sub>经典界面歌词页</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/12-gramophone-player.jpg" width="230" alt="留声机播放界面"><br><sub>留声机播放界面</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/13-apple-music-player.jpg" width="230" alt="Apple Music 风格播放界面"><br><sub>Apple Music 风格</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/14-wave-core-player.jpg" width="230" alt="声波核播放界面"><br><sub>声波核播放界面</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/15-immersive-player.jpg" width="230" alt="封面沉浸播放界面"><br><sub>封面沉浸播放界面</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/16-lyrics-detail.jpg" width="230" alt="歌词详情"><br><sub>歌词 · 翻译与逐字高亮</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/17-playback-queue.jpg" width="230" alt="播放队列"><br><sub>播放队列 · 排序与移除</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/18-visualizer-settings.jpg" width="230" alt="进度条和可视化设置"><br><sub>进度条与音频可视化</sub></td>
  </tr>
</table>

### 统计与设置

<table>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/19-listening-stats.jpg" width="230" alt="听歌统计"><br><sub>听歌统计 · 热力图与排行</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/20-settings.jpg" width="230" alt="设置中心"><br><sub>设置中心 · 集中管理功能</sub></td>
    <td width="33%" align="center"></td>
  </tr>
</table>

## 下载与安装

1. 打开 [Releases](https://github.com/Ryderwe/PrismMusic-Release/releases/latest) 页面。
2. 在最新版本的 **Assets** 中下载 `.apk` 文件。
3. 在 Android 设备上打开 APK，并按系统提示允许本次安装。

系统要求：Android 8.0（API 26）及以上版本。

> 如果系统提示“禁止安装未知应用”，请仅为当前使用的浏览器或文件管理器临时开启安装权限。安装完成后可以关闭该权限。

## 更新与问题反馈

- 新版本安装包与更新说明统一发布在 [GitHub Releases](https://github.com/Ryderwe/PrismMusic-Release/releases)。
- 遇到崩溃、无法扫描、播放失败或界面异常时，请前往 [Issues](https://github.com/Ryderwe/PrismMusic-Release/issues) 反馈。
- 反馈时建议附上手机型号、Android 版本、棱镜音乐版本、复现步骤；如方便，也可附上应用内导出的诊断信息。

## 仓库说明

本仓库是棱镜音乐的官方发布仓库，仅保存软件介绍、演示图片、版本说明和 APK 安装包，不提供应用源代码。请从本仓库的 Releases 页面下载安装包，避免使用来源不明的二次打包版本。

---

<div align="center">

如果棱镜音乐让你的个人音乐库更好用了，欢迎点亮一个 Star。

</div>
