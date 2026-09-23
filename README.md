# Complete Manual: Installing and Running OpenAI Whisper on Google Colab

This guide provides step-by-step instructions for setting up **OpenAI Whisper** in Google Colab using a free GPU.

---

## Prerequisites
- A Google Account (to access [Google Colab](https://colab.research.google.com/)).
- An audio file (`.mp3`, `.wav`, `.m4a`, `.flac`, etc.).

---

## Step 1: Enable Free GPU Acceleration

Whisper runs significantly faster using GPU acceleration.

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com/).
2. In the top navigation menu, click **Runtime** $\rightarrow$ **Change runtime type**.
3. Under **Hardware accelerator**, select **T4 GPU**.
4. Click **Save**.

---

## Step 2: Install and run Dependencies

In the first code cell, run the following commands to install and run OpenAI Whisper and `ffmpeg` (required for processing audio formats):

```bash
!pip install -U openai-whisper
!sudo apt update && sudo apt install -y ffmpeg
!whisper "your_file.mp3" --model medium


