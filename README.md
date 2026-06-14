# Welfare Audio Transcriber

🇯🇵 Japanese Documentation:
[README_JP.md](README_JP.md)

A local AI-powered transcription tool using OpenAI Whisper.


Welfare Audio Transcriber is a local AI-powered transcription tool developed by combining knowledge gained from welfare studies and ICT education.

This project was created to support research activities and welfare-related work that require transcription of recorded interviews and conversations. In many cases, audio data may contain personal or sensitive information. Therefore, this tool performs transcription entirely on a local environment using OpenAI Whisper, without uploading audio files to external transcription services.

The project was inspired by challenges encountered during university research, including interview-based studies and qualitative research on well-being and happiness. It aims to reduce the time required for manual transcription while maintaining privacy and data security.

## Features

* Automatically extracts audio (MP3) from video files (MP4)
* Performs speech-to-text transcription using OpenAI Whisper
* Saves transcription results as text files (TXT)
* Runs entirely on a local environment without external data transmission
* Skips unnecessary audio conversion when an audio file already exists

## Project Structure

* `welfare_audio_transcriber.ipynb`

  * Main Jupyter Notebook for transcription processing
  * Automated MP4 → MP3 → TXT workflow

* `sample/`

  * Sample files for testing and demonstration

* `requirements.txt`

  * Required Python packages

## Environment

* Python 3.13
* OpenAI Whisper
* FFmpeg
* Jupyter Notebook

## Installation

pip install -r requirements.txt

Note: FFmpeg must be installed separately.

## Intended Use

* Interview transcription
* Qualitative research support
* Documentation support in welfare-related fields
* Future applications for speech input and communication support

## Sample Data & Attribution

The sample audio included in this repository was generated using the following service:

Voice by Ondoku3.com (https://ondoku3.com/)

Source Text:

* "I Am a Cat" by Natsume Soseki (Public Domain)

The sample audio is provided solely for demonstration and testing purposes.

