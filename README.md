# Kotobagraph（コトバグラフ）

音声・動画ファイルや録音から、日本語の文字起こしを作る Windows 用の無料アプリです。現在の版は **v2.2.0** です。
OpenAI の音声認識モデル Whisper を使い、すべてお使いのパソコンの中で処理します（音声データは外部に送信されません）。

*A free Windows app that transcribes audio and video files into text, entirely on your own PC, using Whisper models. (Japanese UI only.)*

## できること

- **ファイルを選ぶか、ドロップするだけ**：音声・動画ファイルの文字起こしを始めます
- **GPU か CPU で動く**：AMD / Intel の GPU（Vulkan）か CPU で実行。GPU が無い PC でも CPU で動きます
- **モデルを選べる**：標準の `large-v3-turbo`、日本語特化の `kotoba-whisper-v2.0`、最高精度の `large-v3`、軽くて日本語専用の `haas-ja`（配布版では CPU で処理します）。モデルは初回に自動で取得します
- **録音タブ**：聞こえているアプリ（またはマイク）の音を録音し、そのまま文字起こしへ回せます
- **用語プロファイル**：会議や案件ごとの専門用語を名前を付けて保存し、切り替えて使えます
- **議事録づくりの補助**（AI は別途ご自分で使います）
  - 文字起こし結果を、議事録を作らせる指示文つきでコピー。様式は A 標準型 / B 簡潔型 / C 正式記録型 / D 打合せ・商談メモ型から選べ、追加指示も書けます
  - AI が返した議事録を貼り付け、4 つのデザイン案（紺の社内向け・モノクロの印刷向け・緑のやわらかい・黒と朱の正式向け）から選んで、Word・Outlook 向けにコピー、または HTML で保存
- テキストファイルは、音声ファイルと同じ場所に自動で保存されます

## ダウンロードと使い方

1. [Releases](https://github.com/retzrs-ops/Kotobagraph-release/releases/latest) から、最新の zip をダウンロードします。
2. zip を右クリック →「すべて展開」。展開してできた `Kotobagraph\Kotobagraph.exe` を起動します。インストールは不要です。同じフォルダの `whispercpp_vulkan` は文字起こしのエンジンなので、動かさないでください。
   - 青い警告「WindowsによってPCが保護されました」が出たら、「詳細情報」→「実行」を押してください（電子署名が付いていないための警告です）。
3. 初回の文字起こしで、選んだモデルを自動で取得します（時間がかかります）。
4. FFmpeg は同梱していません。画面に出る「FFmpegを自動ダウンロード」ボタンを押すと取得します。
5. くわしい使い方は、**[説明書](https://retzrs-ops.github.io/Kotobagraph-release/)** をご覧ください。

## 動作環境

- Windows 11（動作の確認はこちらで行っています）
- GPU：AMD / Intel の GPU（Vulkan）か CPU。NVIDIA の CUDA は未対応です。Vulkan のドライバーが無い PC では、文字起こしのエンジンが起動しない恐れがあります（未確認）
- インターネット接続（モデルと FFmpeg のダウンロードに使います。そのあとは、ネットが無くても文字起こしできます）
- 空き容量：使うモデルに応じて、約 1〜4 GB
- モデルと FFmpeg は、`Kotobagraph.exe` と同じ場所の `models` フォルダと `ffmpeg.exe` に保存されます

## ライセンス・免責

- 利用条件は [LICENSE](LICENSE)、同梱している第三者ソフトウェアのライセンスは [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) をご覧ください。
- 文字起こしの結果には誤りが含まれることがあります。大切な用途では、必ずご自身で確認してください。
- ソースコードは公開していません。

(c) 2026 Retzn
