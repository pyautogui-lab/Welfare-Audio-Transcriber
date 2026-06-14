# Welfare Audio Transcriber

English documentation: [README.md](README.md)

研究活動で生じた課題を、ICTを活用して解決することを目的として開発したプロジェクトです。

健康学部における福祉分野の学びとICT副専攻で習得した技術を組み合わせ、研究活動や福祉分野で活用できる文字起こし支援ツールとして開発しました。

近年はAIによる文字起こしサービスが普及していますが、インタビュー調査や相談支援の記録には個人情報が含まれる場合があります。本ツールでは OpenAI Whisper をローカル環境で実行することで、外部サービスへデータを送信することなく文字起こしを行える点を重視しました。

大学で取り組んでいる幸福度調査やインタビュー調査などの質的研究において、録画・録音データの文字化作業を効率化することを目的としています。また、将来的には音声入力支援やコミュニケーション支援など、福祉分野への応用も視野に入れています。

## Features

* MP4動画から音声（MP3）を自動抽出
* OpenAI Whisperによる音声認識
* テキストファイル（TXT）への自動保存
* ローカル環境で完結するため、外部サービスへのデータ送信が不要
* 既存の音声ファイルを検出し、不要な再変換を防止

## Workflow

MP4 Video → FFmpeg → MP3 Audio → OpenAI Whisper → TXT File

## Project Structure

* `welfare_audio_transcriber.ipynb`

  * OpenAI Whisperを利用した文字起こし処理
  * MP4 → MP3 → TXT の自動変換パイプライン

* `sample/`

  * 動作確認用のサンプルデータ

* `requirements.txt`

  * 必要ライブラリ一覧

## Environment

* Python 3.13
* OpenAI Whisper
* FFmpeg
* Jupyter Notebook

## Installation

```bash
pip install -r requirements.txt
```

※ FFmpeg本体は別途インストールが必要です。

## Intended Use

* インタビュー調査の文字起こし
* 質的研究データの作成支援
* 福祉分野における記録作成支援
* 音声入力支援への応用検討

## Sample Data & Attribution

sample/test_speech.mp4 を同梱しています。

本ファイルは動作確認用サンプルとして利用でき、
Notebook を実行することで文字起こし結果を生成できます。


本リポジトリで使用しているテスト用音声は、以下のサービスを利用して生成しています。

Voice by Ondoku3.com (https://ondoku3.com/)

使用テキスト

* 夏目漱石『吾輩は猫である』（著作権消滅作品）

本音声は、本プロジェクトの動作確認および文字起こし機能の検証を目的として掲載しています。
