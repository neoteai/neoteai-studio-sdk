# NeoteAI Studio 与触觉传感器 SDK

当前公开发布包的**模型解算**适用于 **Linux x64 + RTX 50**。

安装包在 Release [`ai_lab`](https://github.com/neoteai/neoteai-studio-sdk/releases/tag/ai_lab) 中下载。安装、配置和运行步骤见本仓库的 `使用说明.md`。

## 内容

- `neoteai-studio-1.1.0.0-x64-linux.AppImage`：上位机，赋予执行权限后直接运行
- `neoteai-studio_1.1.0.0_amd64.deb`：上位机安装包，`sudo dpkg -i` 后运行 `neoteai-studio`
- `tactile-signal-sensor-sdk-1.1.0.0-x64-linux.zip`：SDK，解压到 `~/tactile-signal-sensor-sdk/`
- `shear.onnx`、`fz.onnx`：其它 GPU 或平台重建 engine 时使用
- `使用说明.md`：完整使用说明
- `交付说明.md`：适用范围

上位机 AppImage 与 deb 选其一即可。

## 快速开始

1. 按 `使用说明.md` 第 1 节配置驱动、CUDA 13.0、TensorRT 10.13.3.9、`LD_LIBRARY_PATH` 和相机权限。
2. 上位机：`使用说明.md` 第 2 节。
3. SDK：

```bash
unzip tactile-signal-sensor-sdk-1.1.0.0-x64-linux.zip -d ~/tactile-signal-sensor-sdk
```

Python 使用 `python/demo_sdk.py`，C++ 使用 `example/demo_sdk.cpp`。运行前填写该传感器对应的矫正 YAML，见 `使用说明.md` 第 3 节和第 4 节。

4. RTX 40 等需要重建 engine：`使用说明.md` 第 6 节。转换使用 FP16，输出文件名为 `shear_fp16.engine` 和 `fz_fp16.engine`。
