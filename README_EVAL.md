# Mono2Stereo 评测说明

## 目录结构

```
Mono2Stereo/
├── checkpoint/
│   ├── mono2stereo.ckpt          # 模型权重文件（需下载）
├── depth/
│   └── checkpoints/
│       └── depth_anything_vits14.pth  # 深度估计模型权重（需下载）
├── config/
│   └── train_stereo.yaml         # 配置文件
├── eval_mono2stereo.py           # 评测脚本
└── ...
```

**注意：** 测试集数据与 `Mono2Stereo` 文件夹同级，结构如下：

```
项目根目录/
├── Data/
│   └── mono2stereo-test/         # 测试集根目录
│       ├── animation/
│       │   ├── left/             # 左视角图像
│       │   └── right/            # 右视角图像（Ground Truth）
│       ├── complex/
│       ├── indoor/
│       ├── outdoor/
│       └── simple/
└── Mono2Stereo/                  # 本仓库
```

## 环境配置

1. 创建虚拟环境：

```bash
conda create -n stereo python=3.8 -y
conda activate stereo
pip install -r requirements.txt
```

2. 下载预训练权重：

| 权重文件 | 下载地址 | 放置位置 |
|---------|---------|---------|
| Depth Anything V2 (vits) | [HuggingFace](https://huggingface.co/spaces/LiheYoung/Depth-Anything/tree/main/checkpoints) | `depth/checkpoints/depth_anything_vits14.pth` |
| Mono2Stereo 模型权重 | [百度网盘](https://pan.baidu.com/s/12cG1_o9G8qwkQLKm7B6XNQ?pwd=phns) / [HuggingFace](https://huggingface.co/Two-hot/Mono2Stereo/tree/main) | `checkpoint/mono2stereo.ckpt` |

## 运行评测

在 `Mono2Stereo` 目录下执行：

```bash
python eval_mono2stereo.py
```

### 可选参数

```bash
python eval_mono2stereo.py \
    --config config/train_stereo.yaml \
    --weights checkpoint/mono2stereo.ckpt \
    --encoder vits
```

参数说明：
- `--config`: 配置文件路径，默认 `config/train_stereo.yaml`
- `--weights`: 模型权重路径，默认 `checkpoint/mono2stereo.ckpt`
- `--encoder`: 深度估计模型编码器，默认 `vits`（可选：`vitb`, `vitl`, `vitg`）

## 评测指标

评测脚本会输出以下指标：

| 指标 | 说明 |
|-----|------|
| RMSE | 均方根误差（越低越好） |
| MSE | 均方误差（越低越好） |
| SiLou (SIoU) | 立体 IoU（越高越好） |
| PSNR | 峰值信噪比（越高越好） |
| SSIM | 结构相似性（越高越好） |
| FPS | 推理速度 |

## 输出示例

```
Subset          | RMSE       | MSE        | SiLou      | PSNR       | SSIM       | FPS
-----------------------------------------------------------------------------------------------
animation       | 0.0234     | 0.0005     | 0.3421     | 32.5678    | 0.8234     | 12.34
complex         | 0.0312     | 0.0010     | 0.3156     | 30.1234    | 0.7891     | 11.89
indoor          | 0.0198     | 0.0004     | 0.3687     | 34.0123    | 0.8567     | 13.21
outdoor         | 0.0276     | 0.0008     | 0.3298     | 31.4567    | 0.8012     | 12.05
simple          | 0.0156     | 0.0002     | 0.3912     | 36.2345    | 0.8890     | 14.56
-----------------------------------------------------------------------------------------------
Overall         | 0.0235     | 0.0006     | 0.3495     | 32.8789    | 0.8319     | 12.81
```

## 注意事项

1. **数据路径**：测试集 `Data/mono2stereo-test` 必须与 `Mono2Stereo` 文件夹同级
2. **GPU 内存**：建议使用 8GB 以上显存的 GPU
3. **图像格式**：支持 `.jpg` 和 `.png` 格式的图像
4. **图像分辨率**：输入图像会被调整为 1280×800 进行推理

## 常见问题

**Q: 提示找不到测试数据？**
A: 请确保 `Data/mono2stereo-test` 文件夹位于 `Mono2Stereo` 的上一级目录。

**Q: 如何使用不同的深度模型？**
A: 修改 `--encoder` 参数，并下载对应的权重文件（`vitb`, `vitl`, `vitg`）。

**Q: 显存不足怎么办？**
A: 可以在配置文件中减小 `processing_res` 参数值。
