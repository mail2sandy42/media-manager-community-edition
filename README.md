# Media Manager Community Edition

Welcome to the San Media Manager Community Edition! This application provides a comprehensive suite for organizing, playing, and analyzing your media files.

This guide will walk you through the setup and provide a basic overview of how to use the application's features.

## 1. Installation

The application provides a Windows installer located in the `windows` folder. Due to file size limits, the installer is split into multiple parts.

1. Navigate to the `windows` directory.
2. Ensure you have an extraction tool like [7-Zip](https://www.7-zip.org/) installed.
3. Right-click on the first file, `san-media-manager-1.0.0.7z.001`, and select **7-Zip -> Extract Here** (or use your preferred extraction tool).
4. This will automatically merge all the `.7z` split files (`.001`, `.002`, `.003`) into a single `.msi` installer file.
5. Run the extracted `.msi` file to install the application on your system.

## 2. Setup

### Navigating to Settings

To begin configuring the application, launch the Media Manager and navigate to the **Settings** menu. The settings panel has the following tabs:

| Tab | Purpose |
|-----|---------|
| **General** | Startup behavior, UI customization, explorer tree grouping, reverse geo-location, logging |
| **Develop View** | Layout mode, thumbnail sizes, editor defaults, scroll behavior, AI data insights |
| **Playback And Export View** | Playback navigation, exporter filename format, yt-dlp configuration |
| **AI Features** | llama.cpp setup, scene/object detection models, audio-to-text (Whisper), face detection |
| **Google Sync** | Google Photos OAuth credentials and setup guide |
| **Dropbox** | Dropbox OAuth credentials and setup guide |
| **System And Performance** | FFmpeg path, thumbnail/export concurrency, background job thresholds |

### Configuring FFmpeg

FFmpeg is the most important dependency for this application, powering video processing, rendering, and playback features.

1. [Download FFmpeg](https://www.gyan.dev/ffmpeg/builds/#release-builds) (release builds) if you haven't already.
2. Go to **Settings → System And Performance** tab.
3. Under the **System Performance** section, locate **FFmpeg Library Folder (libs)** and browse to the folder containing `ffmpeg.exe` and `ffprobe.exe`.

### Configuring Face Detection and Speech-to-Text Tools

For advanced capabilities like face detection and speech-to-text processing, you need to configure the respective executable tools.

1. The necessary executables are included alongside this application. You can find them in the `dependencies` folder (located at `dependencies\`).
2. Go to **Settings → AI Features** tab.
3. Under the **Face Detection** section, enable **Enable Face Detection** and set the **Face Detector Executable** path to the face detector executable in the `dependencies` folder.
4. Under the **Audio to Text Conversion** section, enable **Enable Audio to Text Conversion** and set the **Speech-to-Text Executable** path to the speech-to-text executable in the `dependencies` folder.
5. Optionally configure GPU usage, Whisper model size, model download folder, and language settings in the same section.

### Configuring AI (llama.cpp and Vision Models)

If you wish to use the AI scene/object detection and other advanced AI features:

1. Go to **Settings → AI Features** tab.
2. Under the **Llama Configuration** section, set the **Llama Library Folder (libs)** to the folder containing your llama.cpp binaries.
   - Download llama.cpp from the [official releases page](https://github.com/ggml-org/llama.cpp/releases).
3. Under the **Scene And Object Detection** section, enable **Enable Scene and Object Detection Capabilities**.
4. Set the **Llama Model Folder (models)** to the folder where you keep your GGUF model files.
5. Select the **Main Model Filename** and the **Multimedia Projector Filename (mmproj)** from the dropdowns (the app scans the model folder automatically).

#### Recommended Vision Models

Download both files and place them in your model folder:

| File | Download Link |
|------|--------------|
| **Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf** (main model) | [Download from Hugging Face](https://huggingface.co/unsloth/Qwen2.5-VL-7B-Instruct-GGUF/blob/main/Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf) |
| **mmproj-F16.gguf** (multimodal projector) | [Download from Hugging Face](https://huggingface.co/unsloth/Qwen2.5-VL-7B-Instruct-GGUF/blob/main/mmproj-F16.gguf) |

6. Configure GPU layers, context size, and other server parameters under **Llama Configuration** based on your hardware. If you have an NVIDIA GPU, set the **Number of GPU layers** to 32 or higher for best performance.

## 3. Usage

For detailed usage instructions covering the Develop tab, Playback, Export, Tagging, Face Detection, and AI Object Detection, see the [Usage Guide](USAGE.md).
