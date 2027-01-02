# 速录宝 — 六合彩录单软件开放参考手册与 49 码数据集

面向香港、新澳门、老澳门三区六合彩数据整理与实务核算的公开参考仓库，由 **速录宝（SuLuBao）** 团队维护。

- **官方网站**：[https://808008080.xyz/](https://808008080.xyz/)（功能说明与免费在线工具）
- **在线手册网页版**：[https://bryanvalenzuelavsab.github.io/](https://bryanvalenzuelavsab.github.io/)
- **免费工具大厅**：[https://808008080.xyz/tools](https://808008080.xyz/tools)（三区开奖遗漏、路珠、挑码助手、复式胆拖与退水 49 和局计算）
- **开放数据集目录**：[`./data/`](./data/)（`JSON` / `CSV` 跨农历春节自动换肖 49 码结构化数据）

![速录宝 Windows 电脑版分栏订单总表与开奖整行标红实机界面](https://img.808008080.xyz/media/img-454f4cf18a66bee15a47.webp)

---

## 一、客户端能力边界与系统要求

| 维度 | Windows 10/11 电脑版 | Android APK 手机版 |
| --- | --- | --- |
| **系统支持** | Windows 10 / 11（64 位），不支持 Win7 / macOS | Android 主流机型，不支持 iOS |
| **微信自动收单** | 支持连接最新版桌面微信自动识别、入表、回执与分区域定时截单 | 不连接微信，定位外出随身手动/剪贴板/OCR/语音统计 |
| **独立高速手动录单** | 鼠标双击监听、剪贴板自动识别、图片 OCR、语音输入与朗读复核 | 剪贴板粘贴、图片识别、语音输入 |
| **数据与离线安全** | 纯本地加密存储，官方服务器不留存任何用户账本；可选个人坚果云同步 | 纯本地加密，通过文件导入导出与电脑版流转 |
| **覆盖玩法与授权** | 三区 80+ 玩法及「不含特码」；下载完整客户端免费体验，长期授权足额满 365 天包换肖 | 同源 80+ 玩法与开奖标红，支持换机换绑 |

---

## 二、2026 丙午马年 49 码十二生肖对照表

2026 年为丙午马年（春节起算日 `2026-02-17`），本命肖「马」含 `01, 13, 25, 37, 49` 共 5 码，其余十一肖各 4 码：

| 生肖（简/繁） | 家禽 / 野兽 | 码数 | 对应号码 |
| --- | --- | --- | --- |
| **马** / 馬 | 家禽 | 5 码（本命） | `01  13  25  37  49` |
| **蛇** / 蛇 | 野兽 | 4 码 | `02  14  26  38` |
| **龙** / 龍 | 野兽 | 4 码 | `03  15  27  39` |
| **兔** / 兔 | 野兽 | 4 码 | `04  16  28  40` |
| **虎** / 虎 | 野兽 | 4 码 | `05  17  29  41` |
| **牛** / 牛 | 家禽 | 4 码 | `06  18  30  42` |
| **鼠** / 鼠 | 野兽 | 4 码 | `07  19  31  43` |
| **猪** / 豬 | 家禽 | 4 码 | `08  20  32  44` |
| **狗** / 狗 | 家禽 | 4 码 | `09  21  33  45` |
| **鸡** / 雞 | 家禽 | 4 码 | `10  22  34  46` |
| **猴** / 猴 | 野兽 | 4 码 | `11  23  35  47` |
| **羊** / 羊 | 家禽 | 4 码 | `12  24  36  48` |

---

## 三、红蓝绿三波色与 丙午马年纳音五行

- **红波（17 码）**：`01  02  07  08  12  13  18  19  23  24  29  30  34  35  40  45  46`
- **蓝波（16 码）**：`03  04  09  10  14  15  20  25  26  31  36  37  41  42  47  48`
- **绿波（16 码）**：`05  06  11  16  17  21  22  27  28  32  33  38  39  43  44  49`

| 五行 | 码数 | 对应号码 |
| --- | --- | --- |
| **金行** | 10 码 | `04  05  12  13  26  27  34  35  42  43` |
| **木行** | 10 码 | `08  09  16  17  24  25  38  39  46  47` |
| **水行** | 9 码 | `01  14  15  22  23  30  31  44  45` |
| **火行** | 12 码 | `02  03  10  11  18  19  32  33  40  41  48  49` |
| **土行** | 8 码 | `06  07  20  21  28  29  36  37` |

- 结构化数据下载：[`data/mark6-2026-lunar-year.json`](./data/mark6-2026-lunar-year.json) ｜ [`data/mark6-2026-lunar-year.csv`](./data/mark6-2026-lunar-year.csv)

---

## 四、六合彩录单与三区对账实操专栏

- **[2027 羊年六合彩生肖号码对照表：为什么隔一夜，同一条单差出 2,000 块？](https://bryanvalenzuelavsab.github.io/guides/2026-horse-to-2027-goat-lunar-zodiac-shift.html)**（[Markdown](./guides/2026-horse-to-2027-goat-lunar-zodiac-shift.md) ｜ [速录宝官网原文](https://808008080.xyz/a/2026-horse-to-2027-goat-lunar-zodiac-shift)）— 从一条跨年差出 2,000 元的真实单子讲起，5 秒记牢 2027 丁未羊年（2 月 6 日正月初一）换肖与纳音五行顺移的底层规律，附 2026 v
- **[六合彩录单软件怎么选？手敲表格、老脚本和专业客户端用起来差在哪](https://bryanvalenzuelavsab.github.io/guides/liuhecai-ludan-ruanjian-guide.html)**（[Markdown](./guides/liuhecai-ludan-ruanjian-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/liuhecai-ludan-ruanjian-guide)）— 不拿规整的「特码 08 各 100」敷衍测试，直接从 21:20 截单前的高峰实务出发，拆解手工表格、老式微信脚本和本地专业客户端在拆单、连微信、对
- **[速录宝怎么下载安装？三分钟完成首次上手（Windows 电脑版 / 安卓 APK）](https://bryanvalenzuelavsab.github.io/guides/sulubao-official-download-guide.html)**（[Markdown](./guides/sulubao-official-download-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/sulubao-official-download-guide)）— 从哪里取速录宝 Windows 电脑版和安卓 APK、装在哪个盘最省心、打开后先做哪三步试出真实手感，三分钟顺完。
- **[微信自动收单怎么设才稳？从开收前准备到截单前救场的实用写法](https://bryanvalenzuelavsab.github.io/guides/wechat-auto-stats-setup-guide.html)**（[Markdown](./guides/wechat-auto-stats-setup-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/wechat-auto-stats-setup-guide)）— 顺着一晚收单的真实时间线，讲清速录宝 Windows 电脑版「自动」模块的监控管理、申报人档案、三区定时截单，以及突发图片和撤回单时怎么用独立「录单
- **[香港、新澳门、老澳门区别在哪？三区混报不串期实战法](https://bryanvalenzuelavsab.github.io/guides/hk-new-macau-old-macau-draw-differences.html)**（[Markdown](./guides/hk-new-macau-old-macau-draw-differences.md) ｜ [速录宝官网原文](https://808008080.xyz/a/hk-new-macau-old-macau-draw-differences)）— 香港 21:30、新澳门 21:32、老澳门 21:35，三个区 49 码规则一致，真正让人算乱账的是 3 分钟时间差和「澳」字歧义。拆清前缀约定、
- **[复式注数表与胆拖怎么算？连码、连肖带主肖与 0 尾拆档指南](https://bryanvalenzuelavsab.github.io/guides/mark6-multiple-banker-bet-table-formula.html)**（[Markdown](./guides/mark6-multiple-banker-bet-table-formula.md) ｜ [速录宝官网原文](https://808008080.xyz/a/mark6-multiple-banker-bet-table-formula)）— 一张表查全二到五码复式注数，讲透胆拖公式与跨年算账三大暗坑：连肖带当年 5 码主肖拆档、连尾带 4 码 0 尾拆档，以及三中二和二中特开奖后的双档中
- **[退水(FS)、49 号和局与「计本」怎么结账？逐人对账公式手册](https://bryanvalenzuelavsab.github.io/guides/number-49-tie-and-rebate-settlement-guide.html)**（[Markdown](./guides/number-49-tie-and-rebate-settlement-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/number-49-tie-and-rebate-settlement-guide)）— 开奖对账扯皮多半卡在三处：赔率算不算本金、49 号和局给不给退水、退水到底乘哪个数。用四笔混排账单一步步算透，再给一份零争议的 6 行回执模板。
- **[聊天报单奇葩缩写怎么拆？12 条容易算错的口语原句实录](https://bryanvalenzuelavsab.github.io/guides/wechat-order-recognition-238-samples.html)**（[Markdown](./guides/wechat-order-recognition-238-samples.md) ｜ [速录宝官网原文](https://808008080.xyz/a/wechat-order-recognition-238-samples)）— 从多条件交集、生肖数字混排、连肖拖式到不含特码，挑出 12 条最容易让人工算错注数和总额的真实口语原句，逐条拆透错在哪、该怎么核。
- **[港/新澳/老澳 80+ 玩法怎么分？六大类口径与「不含特码」对照](https://bryanvalenzuelavsab.github.io/guides/hk-macau-three-regions-80-playtypes.html)**（[Markdown](./guides/hk-macau-three-regions-80-playtypes.md) ｜ [速录宝官网原文](https://808008080.xyz/a/hk-macau-three-regions-80-playtypes)）— 把三区常见的 80+ 玩法收拢进六大类，讲清哪些只看前 6 正码、哪些算 49 和局、哪些拆主肖与 0 尾，并用同一期 7 球实例演示「不含特码」的
- **[速录宝电脑版和安卓 APK 怎么选？边界差异与双端配合法](https://bryanvalenzuelavsab.github.io/guides/sulubao-windows-vs-android-apk.html)**（[Markdown](./guides/sulubao-windows-vs-android-apk.md) ｜ [速录宝官网原文](https://808008080.xyz/a/sulubao-windows-vs-android-apk)）— 讲清速录宝 Windows 10/11 电脑版与安卓 APK 的真实分工，解释为什么手机端不连微信、不做官方云端同步，以及外出接单后怎么零重复导回电
- **[智慧订单和速录宝是什么关系？原班团队升级对照与迁移指南](https://bryanvalenzuelavsab.github.io/guides/zhihui-dingdan-vs-sulubao.html)**（[Markdown](./guides/zhihui-dingdan-vs-sulubao.md) ｜ [速录宝官网原文](https://808008080.xyz/a/zhihui-dingdan-vs-sulubao)）— 说清早期「智慧订单」与现行「速录宝」的同源演进关系，列出连新版微信、不含特码、安卓 APK 等 5 处真实升级，以及老用户 15 分钟无痛迁移的做法
- **[开奖前怎么看 49 码分布与单码上限？三区看板排查指南](https://bryanvalenzuelavsab.github.io/guides/pre-draw-statistics-and-risk-balance-guide.html)**（[Markdown](./guides/pre-draw-statistics-and-risk-balance-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/pre-draw-statistics-and-risk-balance-guide)）— 很多隐性集中项藏在特码、特肖和波色半波的叠加里。顺着 21:10 到 21:27 的真实节奏，讲透怎么分三区看 49 码排行、拖上限滑块算差额，并扫
- **[统计账本怎么防丢防泄露？纯本地加密与个人坚果云备份指南](https://bryanvalenzuelavsab.github.io/guides/local-encryption-jianguoyun-backup-security.html)**（[Markdown](./guides/local-encryption-jianguoyun-backup-security.md) ｜ [速录宝官网原文](https://808008080.xyz/a/local-encryption-jianguoyun-backup-security)）— 拆清账本丢在 C 盘重装和泄在云端托管的两大隐患，手把手教你怎么把速录宝放 D 盘、配个人坚果云防同步冲突，以及换新机五分钟原样恢复。
- **[五不中到二十四不中怎么算？真实概率、撞球算注与混排避坑](https://bryanvalenzuelavsab.github.io/guides/mark6-5-to-24-buzhong-rules-odds-guide.html)**（[Markdown](./guides/mark6-5-to-24-buzhong-rules-odds-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/mark6-5-to-24-buzhong-rules-odds-guide)）— 算清五不中到二十四不中的真实躲球概率，拆透多码复式「撞中 1 个球还能中几注」的算法，以及生肖数字混排跨年突变成 11 注的经典大坑。
- **[49 码合数、头尾、五门与 012 路怎么算？避开 01/40/49 错表](https://bryanvalenzuelavsab.github.io/guides/mark6-49-numbers-hesum-tail-gate-012-guide.html)**（[Markdown](./guides/mark6-49-numbers-hesum-tail-gate-012-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/mark6-49-numbers-hesum-tail-gate-012-guide)）— 网上流传的老图常把 01 当质数、把 39 二次相加成合 3、把五门当成每门 10 码。用清晰数字一次校对合数、头尾、门段、012 路与质合，查表再

---

> 本手册与开放数据集由 [速录宝官网 (808008080.xyz)](https://808008080.xyz/) 云端自动维护更新，仅用于文本识别、规则速查与统计核算参考。
