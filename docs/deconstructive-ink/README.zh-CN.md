<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/deconstructive-ink/hero-dark.svg">
  <img src="../../assets/deconstructive-ink/hero-light.svg" alt="Jie Mo · 解墨 — connected ink, rich focal detail" width="100%">
</picture>

# 解墨 · Jie Mo

[← LabArt](../../README.md) · [English](README.md)

**实验候选版 · 0.2.0-rc.1**

把可辨认的题材转译为黑白灰水墨：笔路连贯，浓淡相渗，焦点细密，纸白安静。它为具有生图能力的 Agent 提供生成和检查方法，本身不包含模型或水墨模拟引擎。

## 开始使用

通过 GitHub CLI 安装独立 Skill：

~~~sh
gh skill install haorantang97/LabArt plugins/deconstructive-ink/skills/deconstructive-ink@main --agent codex
~~~

或安装 Codex 插件：

~~~sh
codex plugin marketplace add haorantang97/LabArt --ref main
codex plugin add deconstructive-ink@labart
~~~

已经添加 LabArt 时，先运行 `codex plugin marketplace upgrade labart` 再添加插件。安装后新开任务加载 Skill。实际出图需要宿主提供图像生成工具；本包不另行要求 API key。

## 一个具体请求

~~~text
用 $deconstructive-ink 画一台折叠皮腔相机，斜向三分之四视角，竖幅。
镜头和皮腔要能辨认；连接处细密，机身次要边缘融入淡墨。
生成后检查笔路、墨色渗接和细节对比。
~~~

Agent 保留主体、视角、画幅和内容范围，组织简短提示，生成指定数量的图，再检查整体、中尺度笔组和局部细节。下面的相机是**部分符合要求的测试图**：机身和底部的渗接较自然，但机械边界仍过完整。

<img src="../../plugins/deconstructive-ink/assets/examples/camera-candidate.png" alt="实验候选中的折叠皮腔相机水墨图" width="440">

## 视觉标准

- 沿笔迹能读到提按、方向、宽窄与墨量变化。
- 相邻墨层可以渗接，同时保留必要的清楚边和纸隙。
- 在主要接触与转折处集中中小笔痕。
- 安静区域减少细节，清晰与柔和有差别。
- 纸白进入主体内部，也围绕主体形成空间。

## 实验结果

2026-09-20 的测试包含 12 张纯文字生成图和 2 张技法参考探索。2026-12-10 上传时保留这些原图，没有重新生图。

| 题材 | 观察 |
|---|---|
| 折叠相机 | 局部笔路和细节较完整，整体结构仍过于规整封闭。 |
| 肩臂肌肉 | 肌束细线过于均匀，内容范围和裁切有偏移。 |
| 行星撞击 | 运动可读，但仍有闭合球面和独立斑块。 |

这些是 Agent 的定性观察，尚未构成通用风格验证，也未校核解剖准确性。工具没有暴露随机种子和精确模型版本，因此不能把样图差异直接归因于某句提示词。

[14张样图与逐图判断](REPORT.md) · [样图总览](contact-sheet.jpg) · [精确提示词与哈希](manifest.json) · [可本地打开的HTML画廊](gallery.html)

<img src="contact-sheet.jpg" alt="按题材和测试轮次排列的十四张实验图" width="100%">

## 包内容与更新

独立安装目录为 `plugins/deconstructive-ink/skills/deconstructive-ink/`，包含入口、界面配置、四份参考文档、两张实际使用的校准图、版本与许可证。仓库说明和 14 张测试图位于插件包之外。打包时排除了三张未被规则引用的旧校准图，候选规则、提示配方和两张使用中的 PNG 保持原样。

通过上述命令安装的独立 Skill，可先保留本地修改，再给原命令加 `--force` 更新。插件则刷新市场后重新添加，并检查显示版本。发布和文件安装均不代表宿主已激活或视觉效果已经达标。

## 常见问题

**是否模拟真实水墨？** 当前是图像生成与检查流程。早期方向性后处理实验没有纳入默认包。

**是否必须使用参考图？** 默认纯文字生成。校准图只承担限定的技法参考角色，使用时检查主体与构图是否被带偏。

**为什么还是候选版？** 测试仍存在均匀纤维、完整闭合形体和墨色斑块，尚未形成稳定的跨题材表现。

## 贡献与许可

修改规则时，请附精确提示、未经修改的输出、问题所在区域，以及保持主体要求的对照。格式检查与审美判断分别记录。

[包验证记录](VALIDATION.md) · [Skill正文](../../plugins/deconstructive-ink/skills/deconstructive-ink/SKILL.md) · [PolyForm Noncommercial 1.0.0](../../plugins/deconstructive-ink/LICENSE)
