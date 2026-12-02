# SincromisorCLI

かわいいキャラの姿と声になっておしゃべりできるサービス基盤[Sincromisor](https://github.com/Phenomer/Sincromisor)のCLIクライアントです。ブラウザなしで音声認識・音声合成が利用できます。

## 必要なもの

- [Sincromisorサーバー](https://github.com/Phenomer/Sincromisor)
- 音声入出力デバイスをもつ環境
- サーバーに到達できるネットワーク

## インストール

### 依存ライブラリのインストール

```sh
$ sudo apt install libportaudio2
```

Pythonパッケージ管理には[uv](https://github.com/astral-sh/uv)を使用しています。

```sh
$ uv sync
```

### WSL2の場合の追加インストール

PortAudioがPulseAudio経由で音声入出力できるよう、ライブラリを追加でインストールする必要があります。

```sh
$ sudo apt install libasound2-plugins
```

### サウンドデバイスのテスト

`SoundDeviceList.py`を実行すると、利用できるサウンドデバイス一覧と、デフォルトのサウンドデバイスが得られます。

```sh
$ uv run python SoundDeviceList.py
```

```sh
...

Default Input Device:
  Device 1:
    Name: Microphone (2- Shure MV7)
    Host API: 0
    Max Input Channels: 1
    Default Sample Rate: 44100.0

Default Output Device:
  Device 5:
    Name: Headphones (2- Shure MV7)
    Host API: 0
    Max Input Channels: 0
    Default Sample Rate: 44100.0
```

### config.ymlの作成

SincromisorClientの設定ファイルを作成します。

- `examples/config.yml`をコピーし、環境に合わせて`config_url`（推奨）または`offer_url` / `candidate_url` / `ice_server` / `ice_servers`、`talk_mode`を編集してください。
    - `config_url`には Sincromisor の `GET /api/v1/RTCSignalingServer/config.json` を指定します。
    - `config_url`を指定すると、`offerURL` / `candidateURL` / `iceServers` をサーバー設定から自動取得します。
    - `iceServers: []`やICEサーバー未指定も利用できます。STUN/TURNを使わない、相互に到達可能なネットワーク向けです。
    - `candidate_url`を省略した場合は、`offer_url`の末尾`/offer`を`/candidate`に置換して利用します。
- `sender_device`と`receiver_device`の`device`については、`null`にしておくとOSのデフォルトのものが選ばれます。
- 各デバイスのチャンネル数やサンプリングレート、データ型、ブロックサイズは、そのままにしておいてください。
- `talk_mode` は会話なら `chat`（キャラクターと話す）または `sincro`（キャラクターになる）を指定します。チャット専用配置では `chat` を選んでください。
- `config_url` を使うと、起動時に `conversationModes` を確認します。選んだ会話モードを使えない場合は、音声デバイスを開く前に利用可能な値を表示します。一覧を返さない旧サーバーには `offer_url` などの接続設定を直接指定できます。
- 診断用の `echo`（マイク音声の折り返し）と `playback`（サーバーのサンプル再生）は、会話モード一覧にかかわらず選べます。

```sh
$ cp examples/config.yml .
```

```yaml
config_url: "https://sincromisor.example.com/api/v1/RTCSignalingServer/config.json"
# 明示指定したい場合のみ以下を使う（config_url指定時は通常不要）
# offer_url: "https://sincromisor.example.com/api/v1/RTCSignalingServer/offer"
# candidate_url: "https://sincromisor.example.com/api/v1/RTCSignalingServer/candidate"
# ice_server: "stun:stun.example.com:3478"
# ice_servers:
#   - urls: ["stun:stun.example.com:3478"]
talk_mode: "chat"
sender_device:
    channels: 1
    samplerate: 48000
    dtype: "int16"
    blocksize: 960
    device: null
receiver_device:
    channels: 2
    samplerate: 48000
    dtype: "int16"
    blocksize: 960
    device: null
```

## SincromisorClientを実行

`uv run`から`SincromisorClient.py`を実行します。

```sh
$ uv run python SincromisorClient.py
```

会話中は、`text_ch` の `message` に字幕や応答の本文が届きます。同じ `message_id` で字幕が更新される場合があります。`telop_ch` には、返却音声に合わせた発話番号と口形が届きます。以下は表示例です。

```python
['text_ch', {'speech_id': 1, 'message_id': '01J8C7TZG25HF1H9552BRF0QP6', 'message_type': 'user', 'speaker_id': 'user', 'speaker_name': 'ユーザー', 'message': 'こんにちは', 'created_at': 1726987780.12}]
['telop_ch', {'speech_id': 1, 'timestamp': 0.1, 'message': 'こんにちは', 'vowel': 'o', 'text': 'コ', 'length': 0.08, 'new_text': True}]
```

## 音声認識結果テキスト・テロップのテキストの処理をカスタマイズ

`SincromisorRTCClient`の`text_ch_on_message`と`telop_ch_on_message`をoverrideしてカスタマイズできます。

```python
class CustomizedSincromisorClient(SincromisorRTCClient):
    async def text_ch_on_message(self, channel: RTCDataChannel, message: str) -> None:
        print([channel.label, json.loads(message)])

    async def telop_ch_on_message(self, channel: RTCDataChannel, message: str) -> None:
        print([channel.label, json.loads(message)])
```

## RTC互換性の確認

現行のGo/Pion RTCサーバーに対応しています。初回Offerには要求UUIDと改訂番号を付け、
`text_ch`は順序と再送を保証し、`telop_ch`は順序を保証せず再送しません。
aiortcはICE候補を収集したSDPをOfferに含めます。ICE候補を個別送信する経路も改訂番号を付けます。
HTTPエラー・ICE失敗時は接続を閉じて終了します。自動再接続は行いません。

音声デバイスを使わない回帰テストは、リポジトリのルートで実行します。

```sh
uv run python -m unittest discover -s tests -v
```

実サーバーとの確認では、専用のRTCサーバーを`assets/playback/default/`のあるディレクトリから起動し、
到達可能なシグナリングURLを指定します。`echo`で合成音声の往復、`playback`で音声・テキスト・テロップの受信を確認します。
この試験は下流の音声認識・LLM・音声合成サービスと音声デバイスを使いません。

```sh
SINCRO_RTC_TEST_URL=http://127.0.0.1:18088/api/v1/RTCSignalingServer uv run python -m unittest discover -s tests -v
```
