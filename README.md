# Speech recognition model for Smart Kottab (phone)

These files are a converted form of **tarteel-ai/whisper-base-ar-quran**
(https://huggingface.co/tarteel-ai/whisper-base-ar-quran), a Whisper model for
Quran recitation published by Tarteel under the Apache License 2.0 (see
`LICENSE`).

**Changes made:** the weights were converted to ONNX with the sherpa-onnx
exporter (https://github.com/k2-fsa/sherpa-onnx) and the matrix weights
quantised to int8. The model was not retrained.

| File | Bytes | SHA-256 |
|---|---|---|
| `tarteel-base-encoder.int8.onnx` | 29104814 | `a617831ab1fadbb036cd4d60962ea94c4773733c0e4d7dbb5ec552c753061618` |
| `tarteel-base-decoder.int8.onnx` | 130659024 | `1b19292bee6eb2bd1514aa80793b580303b2868f8596ccf1bce79c46f3128c2b` |
| `tarteel-base-tokens.txt` | 866987 | `febeed8e568f92d9ca984580bc2e6b605b867dc5ba4486f9646de381b44a8226` |
