# ai-drawing-prompts

学习与生成 AI 绘图提示词的 DSH（DeepSeek Harness）技能。

本仓库提供**两个可独立使用的部分**，你可以按需选择下载，并用它投喂提示词、训练出符合自己审美的画风库。

## 一、白模规则书（`RULEBOOK.md`）

一份**不含任何具体画风档案与样板**的空白规则模板，只保留可复用的方法论：

- 五槽分离（感受锚 / 画风承载体 / 光影骨架 / 构图骨架 / 内容变量）
- 词性四分法（内容 / 构图 / 画风 / 质量档）
- 抽象词 → 视觉参数词典
- 画风签名向量（7 维）与相似度判定算法
- 画风融合规则
- 引导提问流程
- 装配配比与负面词预算
- 炼化流程（五步法）与交付前自检清单

**适用人群**：想从零开始训练自己审美库的用户。把「§8 炼化流程」跑一遍，投喂你喜欢的一批提示词，即可炼出独属自己的画风档案集。

## 二、成品 skill（`SKILL.md`）

已经炼化**部分提示词**的成品技能（当前版本 v8.43），可直接放进 DSH 的 skills 目录使用。

**成品 skill 的训练提示词主要针对以下模型：**

- Seedream 5.5
- Seedream 5.0 Flash

### 投喂提示词时的注意事项

后续继续训练 / 投喂提示词时，请务必补充两点，以便 skill 更快理解你的需求、更精准地生成提示词：

1. **目标模型**：说明这条提示词是要喂给哪个模型训练的（Seedream 5.5 / Seedream 5.0 Flash 等）。
2. **主观审美感受**：附上你针对该提示词生成出来的图片的**主观审美感受**——哪里好看、哪里不对味、想要什么氛围。让 skill 从「感受」反推参数，而不是死记字面。

## 效果展示

以下为使用本 skill 生成的部分示例图片：

<table>
  <tr>
    <td><img src="images/demo-01.jpg" width="100%"/></td>
    <td><img src="images/demo-02.jpg" width="100%"/></td>
  </tr>
  <tr>
    <td><img src="images/demo-03.jpg" width="100%"/></td>
    <td><img src="images/demo-04.jpg" width="100%"/></td>
  </tr>
  <tr>
    <td><img src="images/demo-05.jpg" width="100%"/></td>
    <td><img src="images/demo-06.jpg" width="100%"/></td>
  </tr>
  <tr>
    <td><img src="images/demo-07.jpg" width="100%"/></td>
    <td><img src="images/demo-08.jpg" width="100%"/></td>
  </tr>
  <tr>
    <td><img src="images/demo-09.jpg" width="100%"/></td>
    <td><img src="images/demo-10.jpg" width="100%"/></td>
  </tr>
</table>

## 安装

把本目录（含 `SKILL.md`）复制到 DSH 的 skills 目录即可：

```
~/.dsh/skills/ai-drawing-prompts/SKILL.md
```

## 版本

成品 skill 当前版本：v8.43

## 许可证

见 [LICENSE](./LICENSE)。
