---
name: talone-color-grading
description: 用 Talone 冷青电影调色体系给照片、生成图和视频套调色：以低饱和冷青电影暗调为核心，含青橙对冲、暖棕暗调、胶片复刻、清透明亮、特殊手法六大家族共 71 条已编目风格，每条都有完整可粘贴的中英文配色提示词。当用户说「用 Talone 调色」「Talone 冷青」「电影冷青色」「蓝调电影感」「柯达 Gold 那套」「按某某风格名调色」或要求把某张图/某段视频调成 Talone 式电影感时使用。完整提示词在同目录 prompts.md，71 条编目在 catalog.md，调色知识库本体在 ~/workspace/color-grading-kb/。
---

# Talone 调色体系

来源：对抖音调色教程账号全部 71 条作品逐条实看编目（2026-12-07），由 Talone 整理成体系。这套调色不是单一滤镜，而是一套以冷青暗调电影感为核心的提示词体系。完整提示词库见同目录 `prompts.md`，逐条编目见 `catalog.md`，开工前先读这两份，以它们为准。

## 触发与选条

- 用户只说「用 Talone 调色」而没点名风格时，默认用 prompts.md 的「0 · 万能母版（核心冷青电影感）」

- 用户点名某个风格名（如电影冷青色、蓝调电影感、柯达 Gold、清透薄荷）时，在 prompts.md 的逐条索引里按名取那一条的短版提示词，再拼上对应家族的完整版

- 用户描述的是场景而不是风格名时，按场景选家族：夜景雾天水面走家族 A 冷青暗调，夕阳灯光走家族 B 青橙对冲或 C 暖金暗调，老照片胶片感走家族 D，清新日常走家族 E，单主体要突出走家族 F

- 选条有歧义且结果差别大时，先给用户 2 至 3 个候选风格名加一句话区别，让用户点一个再生成

## 套用方法

- 生成新图时，把选中的英文提示词放在画面描述之后，主体段写内容，调色段一字不改，保证复用一致性

- 改用户给的照片时，保留主体与构图，只把调色段作为重构要求，并明说只改色不改内容

- 做视频时，同一条调色段逐镜复用，并加上 prompts.md 视频套用说明里的防色偏句子，画幅词写在主体段不写进调色段

- 近似编辑参数（色温、饱和、对比、黑白阶）只在用户要手动调或问参数时给，出处是 prompts.md 母版的参数行，并标注为反推推断值

## 效果对比图

- 同目录 `examples/` 里有 4 张已验收的 Before / After 对比图（电影冷青色、蓝调电影感、日光柯达感胶片、清透薄荷），用户想先看效果时先发对应的那张，再开始生成

- 对比图清单与已知标签瑕疵见 `examples/README.md`，引用时如实带上瑕疵说明

## 交付

- 默认交付调色后的成品加实际使用的完整提示词原文，让用户能自己复用

- 用户只要提示词时，只给提示词，不生成图

- 交付时用一句话点明用了哪一条风格和哪个家族

## 边界与如实说明

- 所有提示词是按实看画面反推的复刻版，不是 Talone 公开的原文 prompt，被问到时如实说明

- 色板 hex 是屏幕目测估算，不是取色器实测，引用时保留这个限定

- 不把原作者的签名、水印或「AI调色PROMPT」字样写进生成要求

- 新发现的 Talone 新作品或用户新存的调色风格，先补进 `~/workspace/color-grading-kb/` 编目，再同步更新本 skill 的 prompts.md 与 catalog.md

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
