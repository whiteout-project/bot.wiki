# 📝 System Requirements

Starting with `v1.3.0`, the bot uses a [custom ONNX model](https://github.com/whiteout-project/captcha-model) for gift code redemption. This means the bot requirements are low enough to run on most free VPS providers. For a list of known working providers, please see below.

Starting 

| Prerequisite  | Minimum                                               | Recommended                                             |
| ------------- | --------------------------------------------          | ------------------------------------------------------- |
| CPU           | 64-bit AMD/ARM Processor with SSE4.1 Support (~2008+) | 64-bit AMD/ARM Processor with AVX/AVX2 Support (~2013+) |
| Memory        | 200 MB Free RAM                                       | 1 GB (for smoother operation)                           |
| Disk Space    | 400 to 500 MB (including all required packages)       | 500 MB to 1 GB (an SSD will increase OCR performance)   |
| GPU           | None                                                  | None                                                    |
| Python        | 3.11 (64-bit version required)                        | 3.12+                                                   |