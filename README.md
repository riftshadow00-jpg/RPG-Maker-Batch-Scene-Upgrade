Workflow Summary

Purpose:
Redraw source art into cleaner modern anime art with better structure, while optionally removing the background.

Recommended models / files needed:
- Main anime SDXL checkpoint (current workflow uses an Illustrious-based checkpoint)
- Anime style LoRA for the final look
- microsoft/Florence-2-large
- ip-adapter-plus_sdxl_vit-h.safetensors
- controlnet-union-sdxl.safetensors
- RMBG-2.0

Recommended control / support models used here:
1. OpenPose = pose control
2. Zoe Depth = depth / body form control
3. Anime Lineart = silhouette / line guidance

What each part is for:
- Florence2 = automatic image description
- JoyTag = automatic anime-style tags
- IPAdapter = reference image guidance
- ControlNet = better anatomy / pose / structure
- RMBG = optional transparent background cutout

Basic flow:
Batch Image Loader -> prompt / guidance generation -> ControlNet guided redraw -> optional background removal -> save output

Custom nodes / extensions used:
- Florence2 nodes
- CXH_JoyTag / Comfyui Joytag
- ComfyUI_IPAdapter_plus
- ComfyUI-ControlNet-Aux
- WAS Node Suite
- KJNodes
- ComfyUI-Image-Saver
- rgthree-comfy

This Model was built for the purpose of upgrading old RPG Maker game’s art to a newer style well respecting the original art style. 
