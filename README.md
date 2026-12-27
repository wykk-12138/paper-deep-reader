# Paper Deep Reader · 论文精读与选题分析

给 Codex 一篇论文，从一个问题读到下一项实验。它会追溯作者为什么选这个题、方法借鉴了哪些工作、实验究竟证明了什么，以及哪些后续方向已经有人做过。

**[安装到 Codex](#安装到-codex)** · **[看一次精读示例](#精读示例)** · **[阅读技能指令](skills/paper-deep-reader/SKILL.md)** · **[English](#english)**

## 安装到 Codex

<!-- release-start -->
在支持 `$skill-installer` 的 Codex 对话中粘贴下面这句话。

```text
$skill-installer 请从 https://github.com/wykk-12138/paper-deep-reader/tree/v1.0.0/skills/paper-deep-reader 安装 paper-deep-reader
```

安装后，在下一条消息里附上论文 PDF 或链接，试试这个例子。

```text
$paper-deep-reader 精读 https://arxiv.org/abs/2612.32755，重点解释为什么动作排序改善了，最终任务成功率却没有跟着提高。
```

也可以[下载技能 ZIP](https://github.com/wykk-12138/paper-deep-reader/releases/download/v1.0.0/paper-deep-reader.zip)，解压后将整个 `paper-deep-reader` 文件夹放入 Codex 的个人技能目录。默认路径为 `~/.codex/skills/`，Windows 用户可在资源管理器地址栏输入 `%USERPROFILE%\.codex\skills`。如果设置了 `CODEX_HOME`，请使用该目录下的 `skills`。

确保文件位置为 `skills/paper-deep-reader/SKILL.md`。如果列表里暂时没有新技能，重新打开 Codex 再试。
<!-- release-end -->

## 能读出什么

| 阅读环节 | 关注的问题 | 交付内容 |
| --- | --- | --- |
| 背景与研究问题 | 哪个观察让既有假设变得可疑？ | 从领域目标到研究缺口的推导，标明前作已解决的部分 |
| 方法设计 | 每个改动针对哪个具体缺口？ | 方法来源、关键公式与例子，区分沿用、迁移、改造和新组合 |
| 实验与证据 | 哪个对照最能检验作者的解释？ | 主张与实验对照表，包含数据来源、样本、环境、基线、结果与证据边界 |
| 结论与选题 | 哪些未来方向仍值得做？ | 最近似论文、重合之处、剩余问题及能检验新想法的最小实验 |

## 精读示例

在 [How World Models Misjudge Actions 的表 19](https://arxiv.org/html/2612.32755v1#A6.T19) 中，给 Reacher 增加历史画面和动作，成功率从 **82.40%** 升至 **94.27%**。这能证明模型从画面中学会了估计速度吗？

| 对照 | 50 步内成功率 |
| --- | ---: |
| 单张当前画面 | 82.40% |
| 重复三次当前画面，同时提供历史动作 | 93.47% |
| 三张真实历史画面，同时提供历史动作 | 94.27% |

保留相同的历史动作后，真实历史画面只多带来 **0.80 个百分点**，95% 置信区间为 [−1.20, 2.93]。这组实验支持增加上下文能提高成功率，尚不足以把收益归因于视觉速度估计。下一步可以独立改变历史动作和速度输入，分辨两种解释。

[继续看 LeWM 案例中的样本筛选、机制归因和闭环结果](skills/paper-deep-reader/references/evidence-checks.md)

## 三种常用问法

先附上要读的材料，再按需要选用下面任意一条。

```text
$paper-deep-reader 认真阅读这篇论文，按四部分精读。重点讲作者怎样从已有工作的局限找到研究问题。
```

```text
$paper-deep-reader 对比这两篇论文。分别列出方法来源、实验和数据集，说明哪些结果可以直接比较。
```

```text
$paper-deep-reader 只根据附件阅读，不联网。找出最关键的负结果，设计一个能排除其他解释的对照实验。
```

本技能只包含 Markdown 指令、示例和界面配置，无需为它单独配置 API 密钥。查找最新研究需要当前会话具备联网检索能力。使用未公开稿件时，可以明确要求只读附件。对原文和数据的核对不等同于独立复现实验。

## English

Paper Deep Reader is a Codex skill for tracing a paper's research question, method origins, experimental evidence and open problems. It separates the authors' claims from observations and interpretation. It can compare papers and suggest a test that would distinguish competing explanations.

Paste this into Codex, then attach a PDF or provide a paper link in your next message.

```text
$skill-installer Install https://github.com/wykk-12138/paper-deep-reader/tree/v1.0.0/skills/paper-deep-reader
```

```text
$paper-deep-reader Read the attached paper in English. Map each central claim to its evidence and identify the closest work on the most promising open question.
```

For offline reading, ask the skill to use only the attached material. Checking current literature requires web access.
