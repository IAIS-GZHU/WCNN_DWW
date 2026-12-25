# DWW and WCNN: Deep Wavelet-Domain Watermarking

This repository brings together **DWW (Robust Deep Wavelet-Domain
Watermarking)** and **WCNN (Wavelet Convolutional Neural Network)** for
embedding and recovering binary messages in images. The instructions below
cover training with `train.py` and inference with `encode.py` and `decode.py`.
Input images are resized to **400 × 400**.

## Installation

The code requires Python 3.7 and TensorFlow 1.13.1:

```bash
conda create -n dww python=3.7
conda activate dww
pip install tensorflow==1.13.1 numpy Pillow opencv-python PyWavelets
```

## Pretrained models

**DWW:** [Download from Baidu Netdisk](https://pan.baidu.com/s/1WM8DSSKlmSmFZlbqg4YMyg)
(password: `rter`).

**WCNN:** [Download from Baidu Netdisk](https://pan.baidu.com/s/1aiLiOtw6CsoWsxBN6FPlkw)
(password: `4gu4`).

Download and extract a pretrained model. For `encode.py` and `decode.py`, pass
the directory containing `saved_model.pb` as the model argument.

For DWW, `bdcn.rar` contains the edge-detection code used to generate edge maps.

The message length (`--secret_size`) must match the selected model. For example,
use `100` for a model trained with a 100-bit message.

## Training

Set `TRAIN_PATH` near the top of `train.py` to the directory containing the
training JPEG images, then run:

```bash
python train.py WCNN_100 --secret_size 100 --num_steps 180000 --batch_size 4
```

The script saves checkpoints, TensorBoard logs, and the exported SavedModel
under `checkpoints/`, `logs/`, and `saved_models/`.

## Encoding

Embed a random binary message in one image:

```bash
python encode.py ./pretrained_model \
 --image ./images_test/im24001.jpg \
 --outputs_dir ./outputs/demo \
 --secret_size 100
```

Use `--images_dir ./images_test` instead of `--image` to process a directory.
The output directory contains watermarked images (`stego/`), comparisons
(`compare/`), metrics, and the generated message (`secret.txt`). Add
`--warp_eval` to evaluate recovery after simulated image distortions.

## Decoding

Decode an image; optionally provide the original binary message to report bit
accuracy:

```bash
python decode.py ./pretrained_model \
 --image ./outputs/demo/stego/im24001.jpg \
 --secret_size 100 \
 --secret 101001
```

Replace `101001` with the original message. Use `--images_dir` instead of
`--image` to decode a directory. `--secret_size` must match the model's message
length.
