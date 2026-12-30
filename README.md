# Audio & Video Transcriber

**Version:** 5.0 Small  
**Platform:** Windows 64-bit  
**File size:** 4.1 MB

## Overview

Convert audio and video recordings into text transcripts and subtitles using OpenAI Whisper.

Swedish is the default language. Multiple other languages are supported.

## Getting Started

1. Open `AudioVideoTranscriber-v5-small.exe`.
2. Connect to the internet on the first launch to download the required components.
3. Click **Browse** and select an audio or video file.
4. Select the spoken language.
5. Check **TXT**, **SRT**, or both.
6. Click **Transcribe**.
7. Find the generated files beside the original recording.

## Output Formats

| Format | Description |
|---|---|
| TXT | Plain text transcript |
| SRT | Subtitles with timestamps |
| Both | Generates both files |

## Supported Files

**Audio**
- MP3
- WAV
- M4A
- AAC
- FLAC
- OGG
- OPUS
- WMA

**Video**
- MP4
- MOV
- MKV
- AVI
- WEBM
- WMV
- MPEG

## Internet Requirements

The small executable downloads approximately 170 MB of components during the first run.

These include:
- Whisper Base speech recognition model
- FFmpeg media processing component

After the initial download, transcription works offline.

The smaller executable uses the same speech recognition model as the previous full-size version.

## Language Support

Swedish is selected by default.

Other options include English, Spanish, French, German, Italian, Portuguese, Chinese, Japanese, Korean, Russian, Arabic, Hindi, and automatic language detection.

For the best results, select the language spoken in the recording.

## Long Recordings

The tool processes recordings in five-minute sections.

Long recordings may take considerable time depending on your computer's processor. Progress is displayed in the application window.

You can click **Cancel** to stop processing.

## Privacy

After the required components have been downloaded, audio processing and transcription take place locally on your computer.

The application does not need to upload your recordings to a transcription service.

## Troubleshooting

**The transcript is empty**

- Check that the recording contains audible speech.
- Select the correct spoken language.
- Try a shorter recording to confirm the tool works.

**The first download fails**

- Check your internet connection.
- Make sure Windows allows the application to access the internet.
- Restart the application and try again.

**Transcription is slow**

- Long recordings require more processing time.
- Close other resource-intensive applications if necessary.

**Some words are incorrect**

Speech recognition can make mistakes, particularly with technical terminology, accents, background noise, or overlapping voices. Review the transcript before using it as a final document.

## System Requirements

- Windows 10 or 11, 64-bit
- Internet connection for initial setup
- Sufficient free disk space for downloaded components and temporary audio files

## Files

`AudioVideoTranscriber-v5-small.exe`

Double-click the executable to start the application.

No account or API key is required.
