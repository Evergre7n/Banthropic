# <picture><source media="(prefers-color-scheme: dark)" srcset="artwork/Banthropic-wordmark-reverse.png" /><img src="artwork/Banthropic-wordmark.png" width="440" alt="Banthropic" /></picture>

**数字作品公共许可证 · 1.0 · 正式版**

> Anthropic与达里奥·阿莫代伊的马不得入内  
> No entry for Anthropic or for Dario Amodei’s horse.

牌子留下，门照开。任何人都能在相同条件下使用、修改和商用作品。需要保留的是整份许可文本，包括那句讽刺。没有人需要认同它。

[中文全文](Banthropic-1.0.zh-CN.txt) · [English text](Banthropic-1.0.en.txt) · [七页中英对照](Banthropic-1.0.pdf) · [English guide](GUIDE.en.md) · [使用示例](EXAMPLES.zh-CN.md) · [下载 1.0](https://github.com/Evergre7n/Banthropic/releases/tag/v1.0)

两种语言的正式文本同等作准。分发时任选一份完整随附即可。Banthropic 1.0 独立发布，未获 OSI 批准。

## 先看你想做什么

- **阅读**　打开对照 PDF。每个条号两侧是对应的中文和英文，正文以两份纯文本为准。仅讨论或转发许可文本，不会让你的项目自动采用 Banthropic。
- **决定采用**　先确认对所列内容有授权权利，再作出明确的采用声明。请明确写出版本号 1.0。后续版本不会自动适用。商用或与其他许可组合前，建议根据具体用途进行法律审阅。
- **再分发**　取得副本的人须同时收到一份完整纯文本及原有署名、版权声明。只给出名称或链接不够。任选中文或英文同一版本，两个版本都含相同的中英文告示。
- **向公众播放或展示**　让观众在观看时能直接阅读、保存全文和权利信息。可放在节目单、展览手册、完整的作品详情或随节目提供的离线资料中。另开下载时，下载包也要带齐。

本仓库的原创指南和示例采用 [Banthropic 1.0](LICENSE)。它们不构成许可条文。许可文本本身的复制适用第 12 条。图形资产另行保留，使用本许可无须展示标志。详见 [NOTICE.md](NOTICE.md)。

## 如何标明适用范围

1. 将采用声明放在项目说明、模型卡、作品说明或随附的权利清单中。在下面的示例里替换方括号内的信息，删除无关行。使用已有笔名即可。
2. 复制本版本的中文或英文完整文本。可把文件重命名为 `LICENSE.txt`。把采用声明、版权人和第三方清单放在固定原文之外。保留所选文本的标题、版本、两句告示、序言说明、全部 12 条及结束标记。
3. 按接收者真实看到的方式测试。断网打开副本，检查许可是否可读。再测试单件下载、App 商店安装包、转码后的文件和第三方平台预览。平台会自动清除元数据时，另配文件或整包交付。
4. 对外传播仅含独立产出的内容时，先判断有哪些部分确实需要依赖本许可。不要仅因工具、训练材料或背景服务使用了 Banthropic 作品就给独立产出附加义务。

### 可复制的采用声明

```text
[作品名称或明确的文件范围]
[原有署名或笔名]
[原有版权声明]

权利人将以上明确列出的内容按 Banthropic 1.0 授权。
完整许可随附于 LICENSE.txt。
另有授权的材料及适用条款见 NOTICES.txt。
```

### 组合项目示例

以下项目和名称均为虚构。文件组织可自定。

```text
Field-Notes/
  LICENSE.txt
  NOTICES.txt
  src/
  photos/
  third-party/
    font/
      LICENSE.txt
```

| NOTICES.txt 中的范围 | 已有署名和版权声明 | 适用规则 |
| --- | --- | --- |
| src/ 中的自有代码 | 浅滩工作室 · © 2026 浅滩工作室 | Banthropic 1.0，全文见根目录 LICENSE.txt |
| photos/ 内 100 张照片 | 岸青 · © 2026 岸青 | 同一版本，共用根目录全文 |
| third-party/font/ | 保留上游提供的全部声明 | 字体自有许可，见同目录 LICENSE.txt，排除在本项目授权之外 |

从照片合集里单独交付一张照片时，图片、完整许可和该照片原有的署名及版权声明需要一起交付。可以发送压缩包或同一封邮件的多个附件。仅在本地解压无需再次附文。

## 不同媒介的操作提示

| 场景 | 交付动作 | 条款 |
| --- | --- | --- |
| 闭源程序或安装包 | 安装包内保留可离线读取的许可文件、对应署名和版权声明。自有增加部分可另订条款。 | 2.4、4–6 |
| 图片、歌曲、视频单件下载 | 交付原文件和配套全文，或使用接收者可以完整读出的嵌入文本。 | 5.1–5.2 |
| 直播、公开放映或展览 | 在活动期间向受众提供完整可留存的节目资料。无须朗读序言或叠加字幕。 | 5.3–5.4 |
| 软件仓库、数据集或模型仓库 | 按组件分清版权与许可。权重或独立分片可分别获取时，让每个独立交付单元都带上所需资料。 | 4、6–7 |
| 用受许可文章训练模型 | 评估实际交付的权重和回答。独立结果没有随附义务。回答若含须依本许可提供的片段，随该次交付或传播提供全文及相应信息。 | 1.3、7 |
| 已发布的错误版本 | 先停止违规，修复受控渠道，向可触达的既有受众合理补供，记录发现与补正日期。 | 9 |

**标识符示例。** 在需要本地标识的 SPDX 2.3 文档中，可使用 `LicenseRef-Banthropic-1.0`，并在该文档的提取许可信息中记录实际随附的文本。这是文档内的自定义引用。它不代表已获 SPDX 分配或 OSI 批准，也不能替代许可全文。详见 [SPDX 表达式](https://spdx.github.io/spdx-spec/v2.3.1/SPDX-license-expressions/)和[第 10 节](https://spdx.github.io/spdx-spec/v2.3.1/other-licensing-information-detected/)。

## 字标与马头图案

字标中的首字母 B 就是整颗马头。纯白的反斜杠从耳间垂到字母底线，形成一绺额发。后面的九个小写字母也用曲线绘制，打开 SVG 无须安装字体。

| 图形 | 浅底 | 深底 | 分层源文件 |
| --- | --- | --- | --- |
| 完整字标 | [SVG](artwork/Banthropic-wordmark.svg) · [透明 PNG](artwork/Banthropic-wordmark.png) | [SVG](artwork/Banthropic-wordmark-reverse.svg) · [透明 PNG](artwork/Banthropic-wordmark-reverse.png) | [分层 SVG](artwork/Banthropic-wordmark-editable.svg) |
| 马头 B | [SVG](artwork/Banthropic.svg) · [透明 PNG](artwork/Banthropic.png) | [SVG](artwork/Banthropic-reverse.svg) · [透明 PNG](artwork/Banthropic-reverse.png) | [分层 SVG](artwork/Banthropic-editable.svg) |

[字标预览](artwork/Banthropic-signature.png)和[马头预览](artwork/Banthropic-horsehead.png)使用象牙白底。主色为暖墨黑 `#211F1C`，反白用象牙白 `#F8F6F0`。额发 `backslash-forelock` 为实心纯白 `#FFFFFF`，与背景透明区分开。分层版可单独调整眼睛、鼻孔、嘴、面颊和上下字腔。若软件不支持蒙版，请用常规 SVG。

## 名字背后的笑话

Banthropic 把 ban 和 Anthropic 叠在了一起。马叫 Calypso。达里奥·阿莫代伊在[《时代》人物特写](https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei/)里谈到，自己在意大利时会向马讲述重大决定，再观察它的表情。「灵魂交流」是对此的幽默概括。没有任何条款要求征求马的意见。

本项目独立创作，与 Anthropic、达里奥·阿莫代伊及其他同名项目无隶属、赞助或背书关系。
