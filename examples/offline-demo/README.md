# Offline assembly example

This example uses an original chart of synthetic values as a supplied background. It exercises the repository’s image-reuse and PowerPoint text-overlay path. It does not exercise an image-generation API or establish model availability.

The input files are `plan.json` and `images/slide-01.png`. The values and intervals are illustrative, not research results. The chart remains raster content. The editable deck has a native title text box and a native note text box.

From the repository root, after installing `python-pptx` in the project environment:

```bash
python3 super-ppt/scripts/super_ppt_pipeline.py examples/offline-demo/plan.json \
  --reuse-images --image-dir examples/offline-demo/images \
  --output examples/offline-demo/visual-proof.pptx \
  --editable-output examples/offline-demo/editable.pptx \
  --prompt-out examples/offline-demo/prompts.md \
  --manifest-out examples/offline-demo/manifest.json
```

Keep all supplied images present. In the current script, `--reuse-images` generates any missing image through the configured API rather than refusing it. The supplied complete example needs no API call or key.

The manifest’s model field records the script configuration, not evidence of an API call. This example was assembled offline on 2026-09-22 and rendered for visual inspection with LibreOffice.
