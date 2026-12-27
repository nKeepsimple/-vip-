# 番茄小说风格 Android 阅读器

一个专注看小说的 Android 阅读器：无广告书城、书架、搜索、章节预取秒切、离线下载、智能朗读与五种翻页。

> 非官方客户端，仅供学习交流；小说内容与接口归原平台所有。

## 📥 下载安装

### 最新版本：v5.0

### 👉 [下载 FqApiClient-final-v5.apk](https://github.com/nKeepsimple/-vip-/releases/download/v5.0/FqApiClient-final-v5.apk)

- 版本：v5.0
- 大小：71.1 MB（74,541,685 bytes）
- SHA-256：`37DAAD42AB0FE8712610577E25A8E3156DCBBDD18A0A3FD9357846E2E3175A82`
- 系统要求：Android 8.0 及以上
- 全部版本：[Releases](https://github.com/nKeepsimple/-vip-/releases)

### 安装方法

1. 下载 APK 到手机。
2. 允许浏览器/文件管理器“安装未知应用”。
3. 点击 APK 安装，覆盖安装即可保留数据。
4. 首次打开等待书城数据加载。

## ✨ 主要功能

- **无广告书城**：搜索、频道 tabs、排行榜、换一换
- **榜单框**：3 列 × 3 行，横向滑动露出下一页，松手自动吸附
- **无限流推荐**：滚到底自动追加新书，不整页刷新、不跳回顶部
- **书架**：加入书架、阅读进度、继续阅读、导入/导出 TXT
- **章节秒切**：缓存 + 后台预取下一章，实测切换约 20–35ms
- **阅读器**：仿真 / 覆盖 / 平移 / 上下 / 无动画 五种翻页
- **阅读设置**：亮度、护眼、字号、字体、8 种主题色、5 种背景、行距
- **翻页交互**：
  - 工具栏显示时，点击正文只关闭工具栏，不翻页
  - 工具栏隐藏时，点左右两侧翻页，点中间显示工具栏
  - 点最后一页/最后一屏自动进入下一章，点第一页自动回上一章
- **正文铺满整页**：工具栏显隐不重排、不改文字格式、不丢字
- **智能朗读**：
  - 在线自然语音（百度优先、Google 备选）
  - 升级版 / 成熟大叔音 / 温柔女声
  - 语速 0.75x–2.0x、定时关闭、-15s
  - 暂停/继续保留当前段进度
  - 朗读段落在正文中高亮，自动翻到对应页
  - 收起播放器后左下角保留迷你播放条
  - 断网自动回退本地语音引擎

## 📱 使用说明

### 阅读器

- 点屏幕中间：显示/隐藏工具栏
- 工具栏隐藏时：点左侧上一页、点右侧下一页
- 工具栏显示时：点正文任意位置只关闭工具栏
- 底部：目录 / 夜间 / 设置
- 右上角：加入书架 / 下载 / 耳机（智能朗读）/ 分享 / 更多
- 右下角圆形「听」：打开智能朗读播放器

### 智能朗读

- 底部「智能朗读」三个音色可切换
- 「边听边读」：回到正文，朗读继续并高亮当前段落
- 迷你条：暂停/继续、关闭、点击主体重新打开播放器
- 章末自动继续朗读下一章

## 📷 界面截图


<img width="558" height="985" alt="image" src="https://github.com/user-attachments/assets/b8a2aa93-8bfa-4862-914e-9f5852e6577a" />
<img width="554" height="964" alt="image" src="https://github.com/user-attachments/assets/cf895104-2716-472e-a61a-7f366592ce29" />
<img width="563" height="992" alt="image" src="https://github.com/user-attachments/assets/21f7dd08-6e94-4afb-b497-b9c3a8bbb0ba" />
<img width="553" height="986" alt="image" src="https://github.com/user-attachments/assets/fe0fb102-96fb-49a1-a9e5-6cf04ea541ed" />
<img width="557" height="982" alt="image" src="https://github.com/user-attachments/assets/f4fcb988-21e2-42ec-b51d-250e9d6d2077" />
<img width="546" height="983" alt="image" src="https://github.com/user-attachments/assets/3ac553b6-e499-4d05-8315-efc57b3929f9" />
<img width="556" height="993" alt="image" src="https://github.com/user-attachments/assets/6c9a83e5-8501-4649-958c-dfaf3fa43bd1" />



## 🛠️ 构建

环境：JDK 17、Android SDK 33、build-tools r35。

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File research\scripts\build_api_client.ps1 -SkipInstall -OutputApk "dist\FqApiClient-final-v5.apk"
📁 目录结构
代码块


research/api-client/src     Android 客户端源码
research/api-client/res     资源文件
research/scripts            构建与实机回归脚本
research/api-client/verify  验证日志与截图
📝 更新日志
v5.0（2026-12-25）
章节缓存 + 预取，下一章切换 20–35ms
智能朗读改在线自然语音，新增音色、语速、定时、-15s
新增智能朗读全屏播放器
正文朗读高亮跟随 + 自动翻页 + 迷你播放条
工具栏显隐不再重排，正文铺满整页
工具栏可见时点正文只关闭不翻页
页面末页点击/横滑自动进入下一章
⚠️ 说明
在线语音依赖网络；离线时自动回退到本地语音。
章评、更多等入口目前为提示占位。
本项目为个人学习项目，与官方无关联。
