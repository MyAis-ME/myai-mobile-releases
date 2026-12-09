# MyAi Mobile v1.0.1 R008 — third-party notices and provenance

**Distribution review incomplete — not a certification of redistribution compliance.**

MyAiS FZE retains ownership of its proprietary application. Third-party components remain subject to their respective terms.

## Native components recorded in R008 build package

- llama.cpp, pinned revision b1b770d: https://github.com/ggml-org/llama.cpp/tree/b1b770d
- stable-diffusion.cpp, master-1091-b9d7176, including pinned ggml submodule: https://github.com/leejet/stable-diffusion.cpp/tree/b9d7176
- aria v0.2.0, commit 8af80a7f900cff1d71aaecfa2929452dc46b520a: https://github.com/matteospanio/aria ; MIT notice already included in APK assets/licenses/aria_MIT.txt.
- Arm KleidiAI v1.32.0: https://github.com/ARM-software/kleidiai/releases/tag/v1.32.0
- Sherpa-ONNX v2.0.1: https://github.com/k2-fsa/sherpa-onnx/releases/tag/v2.0.1 . Packaging modification: ARM64 JNI dependency and ONNX runtime SONAME renamed from libonnxruntime.so to libonnxrt_sh.so to isolate the speech runtime. Original AAR retained by MyAiS.
- ONNX Runtime Android 1.28.0: https://github.com/microsoft/onnxruntime/tree/v1.28.0 ; upstream licence https://github.com/microsoft/onnxruntime/blob/v1.28.0/LICENSE ; third-party notices https://github.com/microsoft/onnxruntime/blob/v1.28.0/ThirdPartyNotices.txt .

## Declared Android dependencies

AndroidX Compose BOM 2024.12.01, Activity Compose 1.10.1, Core KTX 1.15.0, ExifInterface 1.3.7, DocumentFile 1.0.1; Kotlin 2.0.21; PDFBox Android 2.0.27.0; Apache Commons Compress 1.26.2; Google ML Kit text-recognition 16.0.1 and image-labeling 17.0.9. Transitive dependencies require reconciliation against the actual release build.

Google ML Kit terms: https://developers.google.com/ml-kit/terms ; data disclosure guidance: https://developers.google.com/ml-kit/android-data-disclosure .

## Models

The development package states that generative model downloads are separate from the APK and require their applicable model terms. Bundled ML Kit models remain subject to the SDK terms.

## Outstanding before public release

Collect exact upstream copyright/licence/NOTICE files from pinned source caches and resolved Android dependencies, including ONNX third-party notices and the original Sherpa AAR dependencies; review excluded META-INF AL2.0 and LGPL2.1 resources and any associated obligations; confirm SDK disclosure and model terms. This inventory is not a substitute for those full notices.

APK SHA-256: fb197b8bf3da9b709374894c05bbf5bd8152e68025a105bd48d80308439449fe
