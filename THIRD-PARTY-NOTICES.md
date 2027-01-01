# Third-party notices

## Included in this repository

**`worker-tts_v46.mjs`** is a modified and shortened copy of `modules/worker-tts.mjs` of **HeadTTS 1.3.0**
(https://github.com/met4citizen/HeadTTS), MIT License. Changed for this page: its imports point at the package's own files
on the CDN, the timings of the voice model travel with the sound, and the voice comes from a smaller file. The license of HeadTTS:

```
MIT License

Copyright (c) 2025 Mika Suominen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**`lib/danit_fast_voice_v004.bin`** is a changed form of the voice model **Kokoro-82M** (hexgrad,
https://huggingface.co/hexgrad/Kokoro-82M; ONNX form with the times of the sounds: onnx-community,
https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX-timestamped), Apache License 2.0
(https://www.apache.org/licenses/LICENSE-2.0; its text: [LICENSE-APACHE-2.0.txt](LICENSE-APACHE-2.0.txt)). Changed in December 2026: the model's graph without its weights; the same graph
with convolutions calculated by fast transforms and some operators written in another, equal way; further bits for the weights of
the public 8-bit file. `lib/danit_fast_voice_v004.mjs` puts them together in the browser. It is loaded with onnxruntime-web
(MIT License, Copyright (c) Microsoft Corporation) and @huggingface/transformers 4.0.0 (Apache License 2.0).

## Loaded at run time (not included here; each under its own license)

- three.js 0.180.0 (cdn.jsdelivr.net)
- @met4citizen/headtts 1.3 - the voice engine; it loads the Kokoro voice model and the voice "af_bella" from Hugging Face
- @huggingface/transformers 4.3.2 with the speech recogniser onnx-community/moonshine-base-ONNX (Hugging Face)
- on strong computers also @huggingface/transformers 4.4.0 (with its onnxruntime-web) and the second speech recogniser
  onnx-community/cohere-transcribe-2.0-nano-ONNX (Hugging Face), Apache License 2.0
- Smart Turn v3.2, `smart-turn-v3.2-cpu.onnx` of pipecat-ai/smart-turn-v3 (Hugging Face), BSD 2-Clause License,
  Copyright (c) 2024-2025, Daily: it tells whether a visitor has finished a sentence. The page's own reading of the sound for
  it (80 mel bands) is written for this page
- @ricky0123/vad-web 0.0.31 (Silero voice activity detection)
- onnxruntime-web 1.22.0

## On the server

- @anthropic-ai/sdk, installed by the host from npm.
