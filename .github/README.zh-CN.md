<p align="center"><img src="assets/cover.zh-CN.svg" alt="先审阅幻灯片视觉稿，再把确认后的图片与可编辑文字组装为 PowerPoint。" width="100%"></p>

<p align="center"><a href="README.md"><img src="assets/lang-en.svg" alt="Read in English" width="132" height="40"></a> <a href="README.zh-CN.md"><img src="assets/lang-zh.svg" alt="切换到简体中文" width="132" height="40"></a></p>

# Super PPT

**先审阅幻灯片视觉稿，再把确认后的图片与可编辑文字组装为 PowerPoint。**

[项目使用与维护入口](../README.md) · [报告问题](https://github.com/thejaytang/Super-PPT-with-chatgpt-image-2/issues)

## 1. 能完成什么

- 将视觉确认与精确文字分开，让标题、数字和引用可以继续修改。
- 保留幻灯片计划、提示词和输出清单，便于复查。

### 实际离线组装示例

下图来自本仓库脚本生成的文件。背景为合成数据图，不是图像 API 输出；该示例验证图片与可编辑文字组装，不验证在线图像生成。

![纯图片版本](assets/offline-proof.png)

![加入可编辑标题与注释的版本](assets/offline-editable.png)

[下载视觉稿](../examples/offline-demo/visual-proof.pptx) · [下载可编辑版本](../examples/offline-demo/editable.pptx) · [复现说明](../examples/offline-demo/README.md)

## 2. 从这里开始

[项目指南](../README.md#quick-start)说明完整生成过程。可先检查内置计划，不调用 API：

```bash
python3 super-ppt/scripts/super_ppt_pipeline.py examples/product-strategy.plan.json --dry-run
```

## 3. 使用场景

以下为说明性场景；只有明确链接的运行产物才代表本次检查结果。

| 输入或请求 | 预期结果 |
|---|---|
| 结构化幻灯片计划 | 提示词与用于审阅的视觉稿 |
| 已确认的背景图片 | 标题与注释文字可编辑的 PPTX |

```mermaid
flowchart TD
  N0["材料与幻灯片计划"]
  N1["视觉稿图片"]
  N2["人工确认"]
  N3["图片上叠加可编辑文字"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

## 4. 使用条件与当前边界

早期工作流。需要 Python 3.10+；组装 PPT 需要 python-pptx。图像生成还需要 OpenAI SDK、你的 API key 和所选模型权限，并会产生相应费用。仓库配置为 gpt-image-2，本次没有验证当前模型访问权限。背景仍为位图，并非原生可编辑图表或形状。可下载的离线示例只验证组装流程。

## 5. 资料与来源

下面链接指向实现、操作说明或相关项目，便于进一步判断适用性。

- [技能流程](../super-ppt/SKILL.md)
- [示例计划](../examples/product-strategy.plan.json)
- [可编辑范围](../super-ppt/references/editable-ppt.md)
- [离线组装示例](../examples/offline-demo/README.md)

## 6. 许可与维护

仓库尚未在根目录声明统一许可证；本次展示更新没有改变代码、数据或第三方材料的许可。复用前请确认对应材料的授权。

本页为对外介绍。具体操作、约束和维护说明以链接的项目文档为准。展示页更新：2026-09-22。
