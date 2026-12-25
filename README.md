# Text-Guided Image Editing (CLIP + SAM + Stable Diffusion Inpainting)

A training-free, text-guided local image editing pipeline that combines **CLIP** patch-level semantic localization, **Segment Anything Model (SAM)** automatic mask generation, and **Stable Diffusion Inpainting** for targeted region synthesis, evaluated with **CLIPScore**.

基于 **CLIP + SAM + Stable Diffusion Inpainting** 的零样本（Training-free）文本引导局部图像编辑流程，实现“文本语义定位 → 自动分割 Mask → 局部区域重绘 → CLIPScore 一致性评估”的完整闭环。

## Pipeline Architecture

![Pipeline Architecture](assets/framework.png)

## Qualitative Results

![Qualitative Results](assets/demo_results.png)

## Method Overview

1. **CLIP 语义定位**：计算文本提示与图像网格（patch-level）特征的图文相似度，定位目标区域坐标 `(x, y)`。
2. **SAM 自动分割**：以 CLIP 定位点作为 point prompt，生成目标区域的二值分割 Mask。
3. **Stable Diffusion Inpainting 局部重绘**：仅在 Mask 覆盖区域内按照文本提示进行条件生成，保持背景与非目标区域不变。
4. **CLIPScore 评估**：计算编辑结果与目标文本提示之间的余弦相似度，量化编辑效果。

## Project Structure

```text
text-guided-image-editing/
├── assets/
│   ├── framework.png          # 方法架构图
│   └── demo_results.png       # 局部编辑效果对比图
├── models/
│   ├── clip_utils.py          # CLIP 加载与 patch-level 相似度定位
│   ├── sam_utils.py           # SAM predictor 加载与点提示分割
│   └── diffusion_utils.py     # Stable Diffusion Inpainting 推理封装
├── utils/
│   ├── image_utils.py         # 图像与 Mask 读写工具
│   └── eval_utils.py          # CLIPScore 评估工具
├── main.py                    # 主入口脚本
├── requirements.txt           # Python 依赖清单
└── README.md
```

## Installation

建议创建独立的 Python 虚拟环境后安装依赖：

```bash
conda create -n image-edit python=3.10 -y
conda activate image-edit
pip install -r requirements.txt
```

## Model Preparation

本项目使用 3 个预训练模型，其中 CLIP 与 Stable Diffusion 默认通过 Hugging Face 自动下载并缓存（Linux 默认目录 `~/.cache/huggingface/hub`），SAM 需要手动下载权重文件并通过 `--sam_ckpt` 指定本地路径：

| 模型 | 默认 ID / 权重 | 说明 |
| :--- | :--- | :--- |
| **CLIP** | `openai/clip-vit-base-patch32` | [Hugging Face](https://huggingface.co/openai/clip-vit-base-patch32)，离线使用可通过 `--clip_model` 指定本地目录 |
| **SAM (`vit_b`)** | `sam_vit_b_01ec64.pth` | 从 [segment-anything](https://github.com/facebookresearch/segment-anything) 下载，通过 `--sam_ckpt` 指定路径（必需） |
| **SD Inpainting** | `runwayml/stable-diffusion-inpainting` | [Hugging Face](https://huggingface.co/runwayml/stable-diffusion-inpainting)，离线使用可通过 `--sd_model` 指定本地目录 |

## Quick Start

```bash
python main.py \
  --image /path/to/input.jpg \
  --prompt "a cat wearing sunglasses" \
  --sam_ckpt /path/to/sam_vit_b_01ec64.pth \
  --output_dir outputs/demo \
  --num_inference_steps 30 \
  --guidance_scale 7.5 \
  --seed 42
```

### Outputs

运行完成后，会在 `--output_dir` 目录下保存：
- `original.png`：原始输入图像
- `sam_mask.png`：SAM 生成的分割掩码（白色区域为重绘区域）
- `edited.png`：文本引导局部重绘结果

并在终端输出：
- CLIP 定位目标点坐标 `(x, y)`
- 编辑图像与目标文本的 `CLIPScore`
