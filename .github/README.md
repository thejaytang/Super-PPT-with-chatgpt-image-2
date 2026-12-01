<p align="center"><img src="assets/cover.svg" alt="Review a visual slide draft, then assemble PowerPoint files with editable text over approved images." width="100%"></p>

<p align="center"><a href="README.md"><img src="assets/lang-en.svg" alt="Read in English" width="132" height="40"></a> <a href="README.zh-CN.md"><img src="assets/lang-zh.svg" alt="切换到简体中文" width="132" height="40"></a></p>

# Super PPT

**Review a visual slide draft, then assemble PowerPoint files with editable text over approved images.**

[Project usage and maintenance](../README.md) · [Report an issue](https://github.com/thejaytang/Super-PPT-with-chatgpt-image-2/issues)

## 1. What you can do

- Separate visual approval from exact wording so titles, numbers and citations remain editable.
- Keep slide plans, prompts and an output manifest alongside the deck.

### Actual offline assembly example

These previews come from files produced by this repository’s script. The background is a synthetic-data chart, not an image API output. The example checks image-and-text assembly, not online generation.

![Image-only proof](assets/offline-proof.png)

![Version with editable title and annotation](assets/offline-editable.png)

[Download visual proof](../examples/offline-demo/visual-proof.pptx) · [Download editable version](../examples/offline-demo/editable.pptx) · [Reproduce it](../examples/offline-demo/README.md)

## 2. Start here

The [project guide](../README.md#quick-start) covers generation. First validate the included plan without making an API call:

```bash
python3 super-ppt/scripts/super_ppt_pipeline.py examples/product-strategy.plan.json --dry-run
```

## 3. Use cases

These are illustrative scenarios. Only explicitly linked execution artifacts represent checks performed for this update.

| Input or request | Expected result |
|---|---|
| A structured slide plan | Prompts and a visual proof deck for review |
| Approved background images | A PPTX with editable title and annotation text |

```mermaid
flowchart TD
  N0["Source and slide plan"]
  N1["Visual proof images"]
  N2["Human approval"]
  N3["Editable text over images"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

## 4. Requirements and current limits

Early workflow. Python 3.10+ is required; deck assembly needs python-pptx. Image generation additionally needs the OpenAI SDK, your API key and access to the selected model, and can incur charges. The repository configures gpt-image-2; current model access is not verified here. Background visuals remain raster images, not native editable charts or shapes. The downloadable offline example demonstrates assembly only.

## 5. Documentation and sources

These links identify the implementation, operating instructions or related projects for a closer fit check.

- [Skill workflow](../super-ppt/SKILL.md)
- [Example plan](../examples/product-strategy.plan.json)
- [Editable output boundaries](../super-ppt/references/editable-ppt.md)
- [Offline assembly example](../examples/offline-demo/README.md)

## 6. License and maintenance

No repository-wide license is declared at the root. This presentation update does not change the terms of code, data or third-party material; confirm permission for the material you want to reuse.

This is the public introduction. Linked project documents remain authoritative for operation, constraints and maintenance. Presentation updated: 2026-09-22.

<!-- storage-location -->
---

Storage: materials for this project that are not code (data, documents, large files), if any, are kept in the owner's Google Drive at `归档/ai-lab/Super-PPT-with-chatgpt-image-2/`.
