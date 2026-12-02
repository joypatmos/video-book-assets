# video-book-assets

Public model/asset hosting for the video-book pipeline (LoRA, control images, license notes).
No secrets. Assets are referenced by cloud jobs via public release URLs.

## Releases
- `lora-storybookredmond-v2-r16-20261202`: rank-16 truncated SDXL LoRA `StorybookRedmondV2-KidsBook-KidsRedmAF` (85MB), derived from:
  - Source: https://huggingface.co/artificialguybr/StoryBookRedmond-V2
  - License: CreativeML OpenRAIL-M (`creativeml-openrail-m`); upstream trigger `KidsRedmAF, Kids Book`
  - Truncation: rank 32→16 by SVD (alpha rescaled); intended for local/cloud trial only.
