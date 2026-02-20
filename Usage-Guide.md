# Usage Guide

## Compressing a Single Image

1. In the **Project Tree**, right-click on any image file (`.jpg`, `.png`, `.webp`)
2. In the context menu, click **⚡ Compress Image...**
3. The image is compressed in the background
4. A **notification balloon** appears showing the result

![Context Menu](https://raw.githubusercontent.com/huuhuybn/MiConvert-Image-Compressor-Optimizer/main/screenshots/01-context-menu.png)

## Compressing an Entire Folder

1. Right-click on any **folder** in the Project Tree
2. Select **📁 Compress All Images in Folder...**
3. The plugin scans the folder recursively and compresses all supported images
4. A summary notification shows total savings

## How the Smart Engine Works

### Local Compression (< 2 MB)
- Files under 2 MB are compressed **locally, silently** in the background
- No internet connection required — instant results

### Cloud Compression (> 2 MB)
- Files larger than 2 MB are redirected to **[MiConvert.com](https://miconvert.com)**
- The browser opens automatically with the file ready to upload
- MiConvert's cloud engine achieves higher compression ratios for large files

> 💡 **Tip:** You can adjust the file size threshold in [Settings](Settings).

## Compression Results

![Compression Success](https://raw.githubusercontent.com/huuhuybn/MiConvert-Image-Compressor-Optimizer/main/screenshots/02-compression-success.png)

The notification shows:
- ✅ **File name** that was compressed
- 📊 **Original size** vs **compressed size**
- 💾 **Bytes saved** and **percentage reduction**

## Output Modes

| Mode | Description |
|------|-------------|
| **Overwrite original** | The original file is replaced with the compressed version |
| **Create `_min` copy** | A new file is created with `_min` suffix (e.g., `photo_min.jpg`) |
