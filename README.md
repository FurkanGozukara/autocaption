<!-- SECOURSES:START -->
<div align="center">

# Autocaption: Add Captions to Any Video With Python

**A small Streamlit app by Fictions.ai that writes styled captions onto a video, running from your own computer with Python and ImageMagick.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=msj3wuYf3d8"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **SECourses keeps this copy for its Patreon members.** Our own 1-click installers, apps and updates are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [fictions-ai/autocaption](https://github.com/fictions-ai/autocaption)

Autocaption by Fictions.ai puts captions onto a video. It opens as a Streamlit page in the browser and needs ImageMagick next to its Python packages.

SECourses keeps this copy for its Patreon members. If you need transcripts, subtitles or text descriptions of videos, the SECourses apps below do that locally.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=msj3wuYf3d8"><img src="https://img.youtube.com/vi/msj3wuYf3d8/maxresdefault.jpg" width="100%" alt="Free AI Subtitles for Any Video: OpenAI Whisper Speech to Text on Windows (2022 Guide)"></a><br><a href="https://www.youtube.com/watch?v=msj3wuYf3d8"><b>Free AI Subtitles for Any Video: OpenAI Whisper Speech to Text on Windows (2022 Guide)</b></a><br><a href="https://furkangozukara.com/videos/how-to-do-free-speech-to-text-transcription-better-than-google/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Whisper-WebUI Premium Guide: Transcribe 10 Minutes in 4 Seconds](https://furkangozukara.com/apps/whisper-webui-premium-guide-transcribe-10-minutes-in-4-seconds/): Whisper-WebUI Premium turns video and audio into subtitles and transcripts on Windows; this full guide covers 3 engines, 6 export formats and batch folders.
- [Captioning, Dataset and Image Processing Tools](https://furkangozukara.com/topics/dataset-tools/): Prepare training data and process images: JoyCaption and Qwen VL captioners, caption editor, batch cropping and resizing, similarity sorting, duplicate finder and class image datasets.

## 🧩 Related SECourses apps and posts

- **[SECourses Video Captioner Pro: 1-Click Video, Image & Audio Captions](https://www.patreon.com/posts/168757767)**: SECourses Video Captioner Pro captions video, images and sound, transcribes speech with Whisper and builds training datasets using 21 checkpoint variants. ([guide](https://furkangozukara.com/apps/secourses-video-captioner-pro-1-click-video-image-audio-captions/))
- **[Whisper-WebUI Premium: Fast Speech to Text Transcription App, 1-Click](https://www.patreon.com/posts/145395299)**: Whisper-WebUI Premium turns video or audio into subtitles in 100 languages; its INT8 engine transcribed a 1 hour 29 minute lecture in 32 seconds. ([guide](https://furkangozukara.com/apps/whisper-webui-premium-fast-speech-to-text-transcription-app-1-click/))

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# autocaption
[![Run on Replicate](https://replicate.com/chigozienri/autocaption/badge)](https://replicate.com/fictions-ai/autocaption)

Add Nice Captions for your video

## 🚀 Updates
**2023.12.20**
- Release of the first version

## 🔗 Requirements

- ImageMagick: download it from the [official imagemagick site](https://imagemagick.org/script/download.php). Follow the instructions appropriate for your operating system.

##  Installation

Clone the repo

    git clone https://github.com/fictions-ai/autocaption

    cd autocaption

Create environment

    python -m venv venv

activate the environment

    venv/Scripts/activate

install

    pip install -r requirements.txt

    

##  Usage

    streamlit run app.py


## Contribution

Your contributions to this project are highly appreciated. When submitting pull requests, kindly include a comprehensive explanation of your modifications

##  License

Copyright 2023 Fictions.ai 

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
