# 速录宝 — 六合彩录单软件开放参考手册与 49 码数据集

面向香港、新澳门、老澳门三区六合彩数据整理与实务核算的公开参考仓库，由 **速录宝（SuLuBao）** 团队维护（纯本地运行的桌面/移动端统计软件，与同名电脑并击打字输入法或录音转文字工具无关）。

- **官方网站**：[https://808008080.xyz/](https://808008080.xyz/?utm_source=github)（功能说明与免费在线工具）
- **在线手册网页版**：[https://bryanvalenzuelavsab.github.io/](https://bryanvalenzuelavsab.github.io/)
- **免费工具大厅**：[https://808008080.xyz/tools](https://808008080.xyz/tools?utm_source=github)（三区开奖遗漏、路珠、挑码助手、复式胆拖与退水 49 和局计算）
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

- **[2027 丁未羊年六合彩生肖号码对照表：对比 2026 马年变动、五行顺移与跨年算账避坑](https://bryanvalenzuelavsab.github.io/guides/2026-horse-to-2027-goat-lunar-zodiac-shift.html)**（[Markdown](./guides/2026-horse-to-2027-goat-lunar-zodiac-shift.md) ｜ [速录宝官网原文](https://808008080.xyz/a/2026-horse-to-2027-goat-lunar-zodiac-shift?utm_source=github)）— 香港、新澳门与老澳门三区统一按农历正月初一换肖：2027-01-01 至 2027-02-05（除夕）共 36 天仍执行 2026 丙午马年规则（马
- **[六合彩录单软件怎么选？手工 Excel、降级脚本与专业客户端实测对比（含避坑清单）](https://bryanvalenzuelavsab.github.io/guides/liuhecai-ludan-ruanjian-guide.html)**（[Markdown](./guides/liuhecai-ludan-ruanjian-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/liuhecai-ludan-ruanjian-guide?utm_source=github)）— 测验一款六合彩录单软件是否靠谱，不能拿两句规整的「特码 08 各 100」试跑，而要看每晚 21:15–21:35 截单前 50 笔混排口语、胆拖连
- **[速录宝官网与正版辨别：避开同名打字软件，及下载安装后 10 分钟实测验收清单](https://bryanvalenzuelavsab.github.io/guides/sulubao-official-download-guide.html)**（[Markdown](./guides/sulubao-official-download-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/sulubao-official-download-guide?utm_source=github)）— 搜索「速录宝」会同时出现电脑并击打字输入法、手机录音转文字 App 与港/新澳/老澳六合彩录单软件三类完全不同的产品。正版六合彩录单软件唯一官网为 
- **[微信自动收单防漏单、撤回单排障与手动双击双保险配置 SOP](https://bryanvalenzuelavsab.github.io/guides/wechat-auto-stats-setup-guide.html)**（[Markdown](./guides/wechat-auto-stats-setup-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/wechat-auto-stats-setup-guide?utm_source=github)）— 微信自动收单真正容易出事故的，集中在 21:25–21:35 的撤回重发单、无前缀跨区混发单、拆成两句话发的半句追补单，以及客户端意外断连。本手册按
- **[香港、新澳门、老澳门六合彩全面对比：开奖时间、落球顺序、混报前缀与防串期 SOP](https://bryanvalenzuelavsab.github.io/guides/hk-new-macau-old-macau-draw-differences.html)**（[Markdown](./guides/hk-new-macau-old-macau-draw-differences.md) ｜ [速录宝官网原文](https://808008080.xyz/a/hk-new-macau-old-macau-draw-differences?utm_source=github)）— 香港每周开奖 3 期（常规周二/四/六 21:30，节假日或金多宝微调），新澳门每日 21:32 开奖，老澳门每日 21:35 开奖——新澳与老澳仅
- **[六合彩复式注数表与胆拖公式完全手册：连码、连肖带主肖、连尾带零尾手算推导](https://bryanvalenzuelavsab.github.io/guides/mark6-multiple-banker-bet-table-formula.html)**（[Markdown](./guides/mark6-multiple-banker-bet-table-formula.md) ｜ [速录宝官网原文](https://808008080.xyz/a/mark6-multiple-banker-bet-table-formula?utm_source=github)）— 常规复式注数统一按组合公式 C(n, k) 计算，胆拖注数按 C(T, K - D) 计算（D 为胆数、T 为拖数、K 为玩法所需数）。实务算账真正
- **[六合彩退水(FS)、49 号和局与「计本」怎么结账？逐人对账与三区盈亏完全公式手册](https://bryanvalenzuelavsab.github.io/guides/number-49-tie-and-rebate-settlement-guide.html)**（[Markdown](./guides/number-49-tie-and-rebate-settlement-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/number-49-tie-and-rebate-settlement-guide?utm_source=github)）— 开奖后对账最常扯皮的三件事：第一，49 号和局退本的订单不计退水(FS)也不算输赢；第二，赔率必须提前分清「计本（含本返还）」还是「净赔（另加本金）
- **[六合彩聊天报单奇葩缩写怎么拆？精选 12 条高危口语原句实录与防错对照字典](https://bryanvalenzuelavsab.github.io/guides/wechat-order-recognition-238-samples.html)**（[Markdown](./guides/wechat-order-recognition-238-samples.md) ｜ [速录宝官网原文](https://808008080.xyz/a/wechat-order-recognition-238-samples?utm_source=github)）— 真实聊天报单从来不是规整表格，而是夹杂着方言省略、乱序分隔符、生肖数字混排和自然口语条件的非标文本。下文直接取出 12 条源自速录宝 238 条实测
- **[港/新澳/老澳六合彩 80+ 玩法全口径手册：六大类细分规则与「不含特码」核对差异](https://bryanvalenzuelavsab.github.io/guides/hk-macau-three-regions-80-playtypes.html)**（[Markdown](./guides/hk-macau-three-regions-80-playtypes.md) ｜ [速录宝官网原文](https://808008080.xyz/a/hk-macau-three-regions-80-playtypes?utm_source=github)）— 香港、新澳门与老澳门三区高频玩法可归为六大类共 80+ 细项：特码与两面(19+)、生肖与连肖(16)、连码与串关(8)、尾数与连尾(11)、波色与
- **[速录宝 Windows 电脑版与安卓手机版 APK 选型对比：双端边界、不互通原因与文件衔接 SOP](https://bryanvalenzuelavsab.github.io/guides/sulubao-windows-vs-android-apk.html)**（[Markdown](./guides/sulubao-windows-vs-android-apk.md) ｜ [速录宝官网原文](https://808008080.xyz/a/sulubao-windows-vs-android-apk?utm_source=github)）— 速录宝双端定位截然不同：Windows 10/11 电脑版是唯一支持连接最新版微信自动收单、分区域定时截单与自动回复回执的主力端；Android A
- **[智慧订单和速录宝是什么关系？原班团队架构演进、实测升级项与老用户迁移指南](https://bryanvalenzuelavsab.github.io/guides/zhihui-dingdan-vs-sulubao.html)**（[Markdown](./guides/zhihui-dingdan-vs-sulubao.md) ｜ [速录宝官网原文](https://808008080.xyz/a/zhihui-dingdan-vs-sulubao?utm_source=github)）— 「速录宝」与早期「智慧订单」出自同一支研发团队。早期智慧订单奠定了分栏表格记账与开奖整行标红的基础；随着三区混报、不含特码新玩法、最新版微信适配和外
- **[开奖前 49 码额度分布与单码上限测算 SOP：看板排行、滑块试算与三区集中项排查](https://bryanvalenzuelavsab.github.io/guides/pre-draw-statistics-and-risk-balance-guide.html)**（[Markdown](./guides/pre-draw-statistics-and-risk-balance-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/pre-draw-statistics-and-risk-balance-guide?utm_source=github)）— 开奖前最容易看漏的风险不是单笔大额特码，而是多笔看似不大的特码、波色、半波和生肖报单叠加到同一个号码上形成隐性峰值。本手册拆解开奖前 21:00–2
- **[六合彩统计账本怎么防丢失防泄露？纯本地加密架构、3-2-1 备份与个人坚果云配置指南](https://bryanvalenzuelavsab.github.io/guides/local-encryption-jianguoyun-backup-security.html)**（[Markdown](./guides/local-encryption-jianguoyun-backup-security.md) ｜ [速录宝官网原文](https://808008080.xyz/a/local-encryption-jianguoyun-backup-security?utm_source=github)）— 统计账本最怕两件事：一是数据上传到第三方服务器导致隐私泄露或平台停服丢账，二是只存在一台电脑 C 盘里，重装系统或硬盘损坏一夜清零。最稳妥的架构是「
- **[六合彩五不中到二十四不中完全手册：精确数学概率、复式注数速查与生肖混排避坑](https://bryanvalenzuelavsab.github.io/guides/mark6-5-to-24-buzhong-rules-odds-guide.html)**（[Markdown](./guides/mark6-5-to-24-buzhong-rules-odds-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/mark6-5-to-24-buzhong-rules-odds-guide?utm_source=github)）— 常规「k 不中（五不中至二十四不中）」要求所选 k 个号码全部避开当期开出的全部 7 个球（6 正码 + 1 特码），精确数学概率为 C(49 - 
- **[六合彩 49 码合数单双、头尾数、门段与 012 路完全图鉴（含 01 / 40 / 49 常见误区纠偏）](https://bryanvalenzuelavsab.github.io/guides/mark6-49-numbers-hesum-tail-gate-012-guide.html)**（[Markdown](./guides/mark6-49-numbers-hesum-tail-gate-012-guide.md) ｜ [速录宝官网原文](https://808008080.xyz/a/mark6-49-numbers-hesum-tail-gate-012-guide?utm_source=github)）— 网上流传的很多 49 码属性截图存在多处硬伤：错把 01 当质数、把 40 的合数当 0、漏算 5 门多出的 4 个码、把 49 号塞进常规合单统计

---

> 本手册与开放数据集由 [速录宝官网 (808008080.xyz)](https://808008080.xyz/?utm_source=github) 云端自动维护更新，仅用于文本识别、规则速查与统计核算参考。
