# KAIXIN Koubo Skill

![KAIXIN Koubo Skill Banner](assets/banner.svg)

开心短视频口播文案生成器 Skill，用来模仿“开心”类抖音/视频号科技博主风格，生成适合短视频发布的口播文案、标题和话题标签。

## 适合场景

- 生成短视频口播文案
- 生成抖音/视频号爆款文案
- 为 AI 工具、产品、新闻、热点写推广脚本
- 写“开心风格”“科技博主风格”“情绪化开场”的内容

## 风格特点

![文案生成流程](assets/workflow.svg)

- 情绪化开场，先抓住注意力
- 口语化表达，像真人在镜头前说话
- 反转叙事，制造“万万没想到”的感觉
- 夸张渲染，突出产品或事件的冲击力
- 本土化幽默，适合中文短视频语境

## 目录结构

```text
.
├── assets/
│   ├── banner.svg
│   ├── output-structure.svg
│   └── workflow.svg
├── SKILL.md
├── references/
│   ├── examples.md
│   └── patterns.md
└── README.md
```

## 使用方式

把这个目录放到 Codex 或 Claude 的 skills 目录下即可使用。

示例请求：

```text
帮我用开心风格写一条关于某个 AI 工具的短视频口播文案
```

```text
根据这个产品介绍，生成一个抖音爆款口播脚本，要情绪化一点
```

## 文件说明

- `SKILL.md`：Skill 主文件，定义触发场景、风格规则和写作流程。
- `references/patterns.md`：句式、结构和标题模板库。
- `references/examples.md`：参考案例库。

## 输出建议

![推荐输出结构](assets/output-structure.svg)

生成内容通常包含：

- 爆款标题
- 30-60 秒口播文案
- 结尾行动召唤
- 2-5 个话题标签
