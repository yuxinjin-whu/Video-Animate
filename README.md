# Video-Animate: Human Dance Video Generation

**Animates a photo of a person so that they follow the movements in a dance video.**

This was my Bachelor's thesis at Wuhan University (2024). It builds on [MagicAnimate](https://github.com/magic-research/magic-animate), a video generation method based on Stable Diffusion.

![Model overview](results/model.png)

## The idea

MagicAnimate follows the movement with DensePose, which describes the surface of the body but has little detail for the face and hands. I added a second ControlNet, guided by [DWPose](https://github.com/IDEA-Research/DWPose), which has key points for the face and each finger.

Both ControlNets are pretrained and stay fixed. Their outputs are added together and guide the denoising network at every step, so no extra training is needed.

## Result

![Comparison](results/result.png)

*Top: the original video. Middle: this project, with DensePose and DWPose. Bottom: DensePose only. The red boxes mark differences in the face and hands.*

This is a visual comparison on one example, not a measured result.

## What I changed

| File | Change |
|---|---|
| `magic-animate-2controler/magicanimate/pipelines/pipeline_animation.py` | Runs two ControlNets and combines their outputs |
| `magic-animate-2controler/magicanimate/pipelines/animation.py` | Loads the second ControlNet and the second pose video |
| `magic-animate-2controler/configs/prompts/animation.yaml` | Settings for both ControlNets and both pose videos |
| `Dwpose/prepare_dwpose.py` | Turns a video into a DWPose video |
| `Prepare_video/prepare_video_Tiktok.py` | Turns image folders into videos |

The rest of `magic-animate-2controler/` is the original MagicAnimate code.

## How to run

You need an NVIDIA GPU. All paths below are inside `magic-animate-2controler/`.

1. Install MagicAnimate and download its models into `pretrained_models/`, as described in [its README](magic-animate-2controler/README.md).
2. Download [control_v11p_sd15_openpose](https://huggingface.co/lllyasviel/control_v11p_sd15_openpose) into `pretrained_models/MagicAnimate/control_v11p_sd15_openpose/`.
3. Run the included example:

```bash
cd magic-animate-2controler
bash scripts/animate.sh
```

To use your own photo and dance video, create a DensePose video and a DWPose video (see `Dwpose/prepare_dwpose.py`), then change `source_image`, `video_path` (DensePose) and `video_path1` (DWPose) in `configs/prompts/animation.yaml`.

The Gradio demo from MagicAnimate has not been updated for two ControlNets, so use the script above.

## Credits

[MagicAnimate](https://github.com/magic-research/magic-animate) (BSD 3-Clause), [DWPose](https://github.com/IDEA-Research/DWPose), [DensePose](https://github.com/facebookresearch/detectron2/tree/main/projects/DensePose) and [ControlNet](https://github.com/lllyasviel/ControlNet). `prepare_dwpose.py` is based on [controlnet_aux](https://github.com/patrickvonplaten/controlnet_aux) and [magic-animate-modified](https://github.com/quocanh34/magic-animate-modified).
