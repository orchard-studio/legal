---
layout: default
title: Privacy Policy - SpeakLoop
---

# Privacy Policy / プライバシーポリシー

**SpeakLoop**

**Last updated / 最終更新: December 14, 2026**

---

## English

### Overview

SpeakLoop ("the App") is developed by Orchard Studio. This Privacy Policy explains how the App handles your audio recordings, study logs, subscription verification data, and optional API keys.

### Local-First Design & No Account Registration

SpeakLoop does **not** require account registration, sign-in, or personal profile information. Your voice recordings, study logs, and phrasebook are stored locally on your device.

#### Data Stored Locally on Your Device

- **Voice recordings**: Saved as local `.m4a` audio files in the App's private Documents directory on your device. You can delete individual entries or clear all audio caches at any time in Settings.
- **Study logs and phrasebook**: Coaching results, transcripts, shadowing scripts, and custom phrases are stored locally using Apple's SwiftData framework.
- **API keys (optional BYOK mode)**: If you choose to configure your own API key (Google Gemini, OpenAI, or Anthropic Claude), the key is stored securely in your device's iOS Keychain and is never transmitted to the developer.

### AI Processing & External Data Transmission

Before the first external transmission for each AI connection mode or provider combination, the App displays an explicit consent dialog explaining what data is sent and where it is sent. You can revoke your consent at any time in **Settings → Data & Support → Data Transmission & Privacy → Reset External Transmission Consent**.

#### 1. Managed AI Mode (Default in v1.3.0+)

When you request AI coaching or AI topic generation in Managed AI mode (free trial or SpeakLoop Pro subscription):

- **Data sent**:
  - For AI coaching: your voice recording (`.m4a` audio) and up to 5 candidate expressions from your phrasebook.
  - For AI topic generation: your selected difficulty level, candidate phrasebook expressions, and recent topic prompts (to avoid duplicates).
- **Recipients & path**: Data is transmitted over HTTPS through Orchard Studio's relay server (**Cloudflare Workers**, `speakloop-api.orchardstudio.app`) to **Google Gemini Paid API** (`generativelanguage.googleapis.com`) solely to generate coaching feedback or speaking topics.
- **Zero content retention on our relay**: Orchard Studio's relay server does **not** store, log, or inspect your voice recordings, transcripts, coaching results, or phrasebook expressions.
- **Google Gemini Paid API**: Requests use Google's Paid Services tier, under which Google does not use prompts or audio to train its AI models (subject to Google's standard temporary retention for abuse monitoring under the Gemini API Terms of Service).
- **Minimal anti-abuse and quota records**: To enforce free trial limits, subscription fair-use quotas, and prevent abuse without user accounts, our Cloudflare Workers Durable Object stores only:
  - Apple App Attest public key identifiers and assertion counters (for free trial device integrity verification)
  - A cryptographic hash of Apple StoreKit's `originalTransactionId` and subscription environment (for SpeakLoop Pro quota verification)
  - Usage counts, short-lived cryptographic nonces, and short-lived hashed IP rate-limit counters
  - No names, email addresses, Apple IDs, or advertising identifiers are collected.

#### 2. Bring Your Own API Key (BYOK) Mode (Optional)

If you choose to use your own API key in **Settings → Advanced: Use Your Own API Key**, SpeakLoop does **not** use any developer backend server. When you request AI coaching or topic generation, your voice recording (or transcript) and selected expressions are sent **directly from your device** to the third-party AI provider you configured:

- Google Gemini API (`generativelanguage.googleapis.com`)
- OpenAI API (`api.openai.com`)
- Anthropic Claude API (`api.anthropic.com`)

When using Anthropic Claude:
- If you have also configured an OpenAI API key in the App, your voice recording is sent to OpenAI's audio transcription endpoint (`api.openai.com`) before the resulting text is sent to Anthropic Claude (`api.anthropic.com`).
- Otherwise, the App uses Apple's Speech framework (`SFSpeechRecognizer`) to transcribe your recording; on-device recognition is preferred when supported, and otherwise Apple may process audio under Apple's privacy terms.

### Subscriptions & Payments

SpeakLoop Pro subscriptions are processed exclusively by Apple via the App Store (StoreKit 2). Orchard Studio does not collect or store your payment card details or Apple ID.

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
- Uninstalling the App from your device (all local recordings, logs, and settings are removed immediately, and any residual App Keychain items are automatically cleared on a fresh reinstall)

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

SpeakLoop（以下「本アプリ」）は Orchard Studio が開発しています。本プライバシーポリシーは、本アプリにおける録音音声・学習ログ・サブスクリプション検証情報・任意の API キーの取り扱いについて説明するものです。

### アカウント登録不要・端末内保存の基本設計

本アプリはアカウント登録・ログイン・個人プロフィールの入力を**必要としません**。録音音声、添削履歴、表現帳はユーザーの端末内に保存されます。

#### 端末内に保存されるデータ

- **録音音声**: 端末内のアプリ専用 Documents 領域に `.m4a` ファイルとして保存されます。個別の削除や、設定画面からの音声キャッシュ一括削除がいつでも可能です。
- **学習履歴・表現帳**: 添削結果・文字起こし・音読スクリプト・表現帳データは Apple の SwiftData により端末内に保存されます。
- **APIキー（上級者向け・任意）**: ユーザーが任意で登録した Google Gemini / OpenAI / Anthropic Claude の API キーは、端末内の **iOS Keychain** に暗号化保存され、開発者へ送信されることはありません。

### AI 処理と外部データ送信

各 AI 利用方式・プロバイダの初回送信前には、送信されるデータと送信先を明示した確認ダイアログを表示します。同意は **設定画面 →「データとサポート」→「データの送信先とプライバシー」→「外部送信の同意をリセット」** からいつでも撤回できます。

#### 1. おまかせ AI モード（v1.3.0 以降の標準方式）

無料体験または SpeakLoop Pro にて AI 添削・AI お題生成を実行したときに限り、以下のデータが外部送信されます：

- **送信されるデータ**:
  - AI 添削時：録音音声ファイル（`.m4a`）および表現帳から選ばれた候補フレーズ（最大5件）
  - AI お題生成時：選択中の難易度、候補フレーズ、重複回避用の直近のお題テキスト
- **送信経路と送信先**: 上記データは HTTPS 暗号化通信により、Orchard Studio が運用する中継サーバー（**Cloudflare Workers**：`speakloop-api.orchardstudio.app`）を経由して **Google Gemini 有料 API**（`generativelanguage.googleapis.com`）へ送信され、添削結果またはお題の生成にのみ使用されます。
- **中継サーバーでのコンテンツ非保存**: 開発者の中継サーバーは、録音音声・文字起こし・添削結果・表現帳データを**一切保存・記録・閲覧しません**。
- **Google Gemini 有料 API の取り扱い**: Google の有料 API プランを利用しているため、送信データが AI モデルの学習に使用されることはありません（ただし Google の Gemini API 利用規約に基づく不正利用監視目的の一時保持を除きます）。
- **利用回数管理・不正防止のための最小限の保持情報**: アカウント登録なしで無料体験回数・Pro 利用上限・不正アクセスを管理するため、Cloudflare Workers（Durable Objects）には以下のみを保持します：
  - Apple App Attest の公開鍵識別子および署名カウンタ（無料体験時の正規端末検証用）
  - Apple StoreKit 取引情報（`originalTransactionId`）の暗号ハッシュ値および課金環境種別（Pro プランの利用枠管理用）
  - 日次／月次の利用回数、一時的なワンタイムトークン（nonce）、短期の IP ハッシュによるレート制限カウンタ
  - 氏名・メールアドレス・Apple ID・広告識別子（IDFA）等の個人特定情報は一切収集しません。

#### 2. 自分の API キー（BYOK）モード（上級者向け・任意）

設定画面の「上級者向け：自分のAPIキーを使う」からご自身の API キーを設定した場合、**開発者の中継サーバーは一切使用しません**。AI 添削・お題生成を実行したときに限り、録音音声（または文字起こしテキスト）および候補フレーズが端末から**ユーザー指定の第三者 AI プロバイダへ直接送信**されます：

- Google Gemini API (`generativelanguage.googleapis.com`)
- OpenAI API (`api.openai.com`)
- Anthropic Claude API (`api.anthropic.com`)

Anthropic Claude をご利用の場合の音声文字起こし経路は以下の通りです：
- OpenAI API キーも登録されている場合は、音声ファイルを OpenAI API（`api.openai.com`）へ送信して文字起こしを行い、結果テキストを Anthropic Claude API（`api.anthropic.com`）へ送信します。
- OpenAI API キーが未登録の場合は、Apple の音声認識フレームワーク（`SFSpeechRecognizer`）を使用します（対応端末ではオンデバイス処理を優先し、非対応の場合は Apple のプライバシーポリシーに従い Apple サーバーで処理される場合があります）。

### サブスクリプションと課金

SpeakLoop Pro の決済は Apple の App Store（StoreKit 2）を通じて処理されます。Orchard Studio がクレジットカード情報や Apple ID を取得・保存することはありません。

### トラッキング・広告について

- 本アプリは第三者アナリティクス・トラッキング SDK を**使用しません**。
- 本アプリに広告は**含まれません**。
- 個人データの販売や第三者データブローカーへの共有は行いません。

### データの削除

保存されたデータはいつでも以下の方法で削除できます：
- アプリ内で個別の履歴や表現を削除する
- 設定画面から録音音声キャッシュのみ一括削除する
- 設定画面から保存済み API キーを即時に削除する
- 設定画面から外部送信の同意を取り消す
- 端末から本アプリをアンインストールする（端末内の録音・履歴・設定は即時に削除され、Keychain に残る本アプリのデータも新規再インストール時に自動消去されます）

### お子様のプライバシー

本アプリは、13歳未満のお子様から意図的に個人情報を収集することはありません。

### ポリシーの変更

本プライバシーポリシーは随時更新される場合があります。変更は本ページに更新日とともに掲載されます。

### お問い合わせ

本プライバシーポリシーに関するご質問は、以下までご連絡ください：
- メール: [orchard.studio.dev@gmail.com](mailto:orchard.studio.dev@gmail.com)
