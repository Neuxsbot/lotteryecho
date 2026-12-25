# 回声（LotteryEcho）

回声（LotteryEcho）是 NEUXSBOT 的 AI 彩票数据分析与购彩记录复盘工作台，支持彩票历史开奖查询、走势图统计、AI 对话分析和记录复盘。用户可选择彩种、玩法、历史期数和可用模型，在对话中查看数据依据、继续追问，并管理自己的历史记录。

## 立即使用

[打开网页版](https://lotteryecho.tokenme.space/)

## 产品界面

![回声 LotteryEcho AI 彩票数据分析与多轮对话工作台](assets/screenshots/lotteryecho-ai-chat-analysis.png)

## 支持彩种与玩法

目前支持大乐透、双色球、七星彩、排列5、福彩3D、排列3和快乐8。玩法按彩种提供，例如大乐透和双色球的单式、复式、胆拖，七星彩和排列5的按位选数，福彩3D和排列3的直选、组三、组六，以及快乐8的选十、选九、选八、选五。

## 主要功能

### 历史开奖与走势

![LotteryEcho 彩票历史开奖查询与走势图分析](assets/screenshots/lotteryecho-lottery-history-trends.png)

- 查询最新开奖、历史期号和开奖记录，可在彩种间切换查看。
- 选择最近 50、100、500、1000 期或全部可用历史作为分析样本，实际范围按账号权限返回。
- 查看号码频次、冷热与遗漏、奇偶、和值、跨度、分区、位置分布、红蓝球或前后区等样本特征。
- 查看号码重复间隔、分区变化和相邻期开奖状态转移等统计视角。

### AI 对话分析

![回声 AI 彩票分析结果与历史数据分析理由](assets/screenshots/lotteryecho-ai-analysis-results.png)

选择彩种、玩法、样本期数、可用模型和参考组合数量后，AI 会依据所选范围内的真实历史开奖与统计结果解释分析依据并生成候选组合。可在同一对话继续补充问题或调整分析要求，号码格式会按彩种规则校验。

统计与模型输出用于整理历史样本和提供参考，无法预测或保证未来开奖结果，也不构成中奖或收益承诺。

### 记录整理与复盘

![LotteryEcho 私人知识库文件夹与资料对话调用设置](assets/screenshots/lotteryecho-private-knowledge-base.png)

- 上传图片或文件，或粘贴表格记录，整理自己的购彩记录。
- 对照开奖结果复核记录，也可回看号码组合在所选历史样本中的表现。
- 登录后保存记录，之后可在对话中继续调用。
- 私人资料可按文件夹整理，并在需要时用于对话分析。

### MCP 客户端接入

回声也可作为 MCP 服务接入支持 MCP 的 AI 客户端。可以按需查询彩种目录、最新开奖、历史记录和期号，检查记录格式、复盘号码，或在获授权的历史样本上调用模型生成参考组合。

## 账号与数据

使用 NEUXSBOT 中转站账号登录。模型列表按账号可用权限显示，模型调用消耗对应账号余额。未登录时可查看有限范围的公开开奖数据，登录后可使用账号权限内的历史数据、对话记录、购彩记录和会员权益。

客户端不内置完整开奖数据库或模型。开奖数据和模型服务由 NEUXSBOT 服务端按账号权限提供。个人记录按账号隔离，模型生成内容与历史统计仅供参考。

## 应用下载

客户端版本与全部安装包统一发布在 [GitHub Releases](https://github.com/Neuxsbot/lotteryecho/releases/latest)，网页版可直接打开，无需下载客户端。

- **Windows 10/11（x64）**：[下载安装器](https://github.com/Neuxsbot/lotteryecho/releases/latest/download/LotteryEcho-0.2.3-win32-x64.exe)
- **macOS（Apple 芯片）**：[DMG 安装包](https://github.com/Neuxsbot/lotteryecho/releases/latest/download/LotteryEcho-0.2.3-darwin-arm64.dmg) · [ZIP 压缩包](https://github.com/Neuxsbot/lotteryecho/releases/latest/download/LotteryEcho-0.2.3-darwin-arm64.zip)
- **macOS（Intel）**：[DMG 安装包](https://github.com/Neuxsbot/lotteryecho/releases/latest/download/LotteryEcho-0.2.3-darwin-x64.dmg) · [ZIP 压缩包](https://github.com/Neuxsbot/lotteryecho/releases/latest/download/LotteryEcho-0.2.3-darwin-x64.zip)
- **Linux（x64）**：[AppImage](https://github.com/Neuxsbot/lotteryecho/releases/latest/download/LotteryEcho-0.2.3-linux-x86_64.AppImage) · [Debian 安装包](https://github.com/Neuxsbot/lotteryecho/releases/latest/download/LotteryEcho-0.2.3-linux-amd64.deb)
- **Android 7.0 及以上**：[下载 0.2.6 正式签名 APK](https://github.com/Neuxsbot/lotteryecho/releases/download/v0.2.3/LotteryEcho-Android-0.2.6.apk) · [官网备用下载](https://lotteryecho.tokenme.space/downloads/LotteryEcho-Android-0.2.6.apk)
- **iPhone / iPad**　[用 Safari 打开网页版](https://lotteryecho.tokenme.space/)，可选“添加到主屏幕”。目前尚无正式签名的 IPA。
- **网页版**：[立即打开回声工作台](https://lotteryecho.tokenme.space/)

macOS 安装包目前未进行 Apple 公证，首次打开可能需要在系统安全提示中手动允许。

### Android 手机端

![回声 Android 0.2.6 切换模型和思考深度、按住说话、上滑取消](assets/screenshots/lotteryecho-android-026.png)

- **切换模型**　点顶栏模型名，左侧选分组，右侧选模型。菜单底部的五档思考深度始终可见。
- **按住说话**　点麦克风切换到语音模式，按住输入区说话。绿色声波随音量变化，松手发送。上滑到声波变红，松手取消。也可以直接长按麦克风。
- **输入文字和图片**　点键盘图标切回文字输入，点相机拍照，点加号选择图片或文件。

安卓客户端内置中文语音识别，录音在本机处理。首次使用请允许麦克风权限。登录后松手会将识别文字发给所选模型。专有名词、数字可能识别有误。

注册完成后会回到登录框。登录后打开「我的」，可以查看余额、套餐、剩余天数和推广信息，也可以设置出生资料和私人知识库。

从 0.2.4 开始，回声使用固定的安卓签名。启动时自动检查更新，发现新版会下载并校验安装包，最后由你在安卓系统中确认安装。也可在「我的 → 关于」中手动检测。

如果手机上装过旧调试版，请先备份仅保存在本机的资料，再卸载旧版并安装正式签名版。旧版与正式版签名不同，无法直接覆盖。

## 搜索关键词

AI 彩票分析工具、彩票数据分析、彩票历史开奖查询、彩票走势图、购彩记录复盘、大乐透分析、双色球分析、Lottery AI analysis、lottery results、lottery data analysis。

## 项目仓库

此公开仓库用于产品介绍、网页版入口和应用下载。产品源码保存在 NEUXSBOT 私有仓库，不在此处公开。
