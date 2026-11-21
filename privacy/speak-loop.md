---
layout: default
title: Privacy Policy - SpeakLoop
---

# Privacy Policy / プライバシーポリシー

**SpeakLoop**

**Last updated / 最終更新: November 22, 2026**

---

## English

### Overview

SpeakLoop ("the App") is developed by Orchard Studio. This Privacy Policy explains how the App handles your audio recordings, study logs, and API keys.

### No Developer Server / Local-First Design

SpeakLoop does **not** operate any developer backend server. The developer does not collect, receive, or store your voice recordings, transcripts, phrasebook entries, or API keys.

#### Data Stored Locally on Your Device

- **Voice recordings**: Saved as local `.m4a` audio files in the App's private Documents directory on your device. You can delete individual entries or clear all audio caches at any time in Settings.
- **Study logs and phrasebook**: Coaching results, transcripts, shadowing scripts, and custom phrases are stored locally using Apple's SwiftData framework.
- **API keys (BYOK)**: If you choose to configure your own API key (Google Gemini, OpenAI, or Anthropic Claude), the key is stored securely in your device's iOS Keychain and is never stored in plain preferences or transmitted to the developer.

#### Direct Communication with User-Selected Third-Party AI Providers

When you explicitly request AI coaching or AI topic generation, the App sends your audio recording (or transcript) and selected phrasebook expressions **directly from your device** to the third-party AI API provider you selected and configured:

- Google Gemini API (`generativelanguage.googleapis.com`)
- OpenAI API (`api.openai.com`)
- Anthropic Claude API (`api.anthropic.com`)

Before the first external transmission to each provider combination, the App asks for your explicit consent. You can revoke your consent at any time in **Settings → "外部送信の同意をリセット（取り消す）"**. Please review the privacy policy and data usage terms of the AI provider you choose to use.

When using Anthropic Claude:
- If you have also configured an OpenAI API key in the App, your voice recording is sent to OpenAI's audio transcription endpoint (`api.openai.com`) for transcription before the resulting text is sent to Anthropic Claude (`api.anthropic.com`).
- Otherwise, the App uses Apple's Speech framework (`SFSpeechRecognizer`) to transcribe your recording; the App uses on-device recognition whenever supported by your device, and otherwise Apple may process the audio on Apple's servers under Apple's privacy terms.

### No Tracking or Advertising

- The App does **not** use third-party analytics or tracking SDKs.
- The App does **not** contain advertising.
- The App does **not** sell or share personal data with data brokers.

### Data Deletion

You can delete your data at any time by:
- Deleting individual logs or phrases inside the App
- Clearing audio caches in Settings while keeping text logs
- Deleting saved API keys immediately in Settings
- Revoking external transmission consent in Settings
- Uninstalling the App from your device (all local recordings, logs, and settings are removed immediately, and any residual iOS Keychain items from the App are automatically cleared on a fresh reinstall)

### Children's Privacy

The App does not knowingly collect personal information from children under 13.

### Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page with an updated date.

### Contact

If you have questions about this Privacy Policy, please contact us at:
- Email: [orchard.studio.dev@gmail.com](mailto:orchard.studio.dev@gmail.com)

---

## 日本語

### 概要

SpeakLoop（以下「本アプリ」）は Orchard Studio が開発しています。本プライバシーポリシーは、本アプリにおける録音音声・学習ログ・APIキーの取り扱いについて説明するものです。

### 開発者サーバー不使用・端末内完結設計

本アプリは**開発者のサーバーを一切使用しません**。録音音声、文字起こし、添削ログ、表現帳データ、APIキーを開発者が収集・閲覧・保存することはありません。

#### 端末内に保存されるデータ

- **録音音声**: 端末内のアプリ専用 Documents 領域に `.m4a` ファイルとして保存されます。個別の削除や、設定画面からの音声キャッシュ一括削除がいつでも可能です。
- **学習履歴・表現帳**: 添削結果・文字起こし・表現帳データは Apple の SwiftData により端末内に保存されます。
- **APIキー（BYOK）**: ユーザーが登録した Google Gemini / OpenAI / Anthropic Claude の API キーは、端末内の **iOS Keychain** に暗号化保存され、開発者へ送信されることはありません。

#### ユーザー指定の第三者 AI プロバイダへの直接送信

ユーザーが AI 添削または AI トピック生成を実行したときに限り、録音音声（または文字起こしテキスト）および候補フレーズが、端末から**ユーザーが選択・設定した第三者 AI プロバイダへ直接送信**されます：

- Google Gemini API (`generativelanguage.googleapis.com`)
- OpenAI API (`api.openai.com`)
- Anthropic Claude API (`api.anthropic.com`)

各送信先の組み合わせごとに、初回送信前には送信先と内容についての明示的な確認ダイアログを表示します。同意は **設定画面の「外部送信の同意をリセット（取り消す）」** からいつでも撤回できます。送信先プロバイダでのデータ取り扱いについては、ご利用になる各プロバイダのプライバシーポリシーおよび利用規約をご確認ください。

Anthropic Claude をご利用の場合の音声文字起こし経路は以下の通りです：
- 本アプリに OpenAI API キーも登録されている場合は、音声ファイルを OpenAI API（`api.openai.com`）へ送信して文字起こしを行い、その結果テキストを Anthropic Claude API（`api.anthropic.com`）へ送信します。
- OpenAI API キーが未登録の場合は、Apple の音声認識フレームワーク（`SFSpeechRecognizer`）を使用して文字起こしを行います（端末が対応している場合はオンデバイス処理を優先し、非対応端末では Apple のサーバーで Apple のプライバシーポリシーに従って処理される場合があります）。

### トラッキング・広告について

- 本アプリはアナリティクス・トラッキング SDK を**使用しません**。
- 本アプリに広告は**含まれません**。
- 個人データの販売や第三者データブローカーへの共有は行いません。

### データの削除

保存されたデータはいつでも以下の方法で削除できます：
- アプリ内で個別の履歴や表現を削除する
- 設定画面から録音音声キャッシュのみ一括削除する
- 設定画面から保存済み API キーを即時に削除する
- 設定画面から外部送信の同意を取り消す
- 端末から本アプリをアンインストールする（端末内の録音・履歴・設定は即時に削除され、iOS Keychain に残るキーも新規再インストール時に自動消去されます）

### お子様のプライバシー

本アプリは、13歳未満のお子様から意図的に個人情報を収集することはありません。

### ポリシーの変更

本プライバシーポリシーは随時更新される場合があります。変更は本ページに更新日とともに掲載されます。

### お問い合わせ

本プライバシーポリシーに関するご質問は、以下までご連絡ください：
- メール: [orchard.studio.dev@gmail.com](mailto:orchard.studio.dev@gmail.com)
