<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="TalkShelf">
</p>

<h1 align="center">TalkShelf</h1>

<p align="center">
  <strong>Mac版カカオトークの広告欄に時計・カレンダー・メモを ― メニューバーから</strong><br>
  Mac版カカオトークは、メインウィンドウの下部に広告用の欄（400×100）を確保しています。TalkShelfはそこに広告が読み込まれないようにし、代わりに自分の時計・カレンダー・メモ・画像を置きます。Apple siliconとIntelのMacに対応しています。
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/Joowonoil/TalkShelf?label=Latest%20Release&color=5B5BD6" alt="Latest Release">
  <img src="https://img.shields.io/github/downloads/Joowonoil/TalkShelf/total?label=GitHub%20Downloads&color=green" alt="GitHub Downloads">
  <img src="https://img.shields.io/badge/Price-Free-green" alt="Free">
  <img src="https://img.shields.io/badge/Platform-macOS%2026.0+-blue" alt="Platform macOS 26.0+">
  <img src="https://img.shields.io/badge/Architecture-Apple%20Silicon%20%7C%20Intel-purple" alt="Apple Silicon and Intel">
</p>

<p align="center">
  <a href="https://github.com/Joowonoil/TalkShelf/releases/latest/download/TalkShelf.dmg">ダウンロード</a> · <a href="https://ramterstudio.com/talkshelf/ja/">ウェブサイト</a> · <a href="https://github.com/Joowonoil/TalkShelf/issues">お問い合わせ</a>
</p>

<p align="center">
  <a href="https://github.com/sponsors/Joowonoil"><img src="assets/sponsor-hamster.svg" alt="Feed the hamster: sponsor the developer on GitHub Sponsors" height="74"></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b></p>

> TalkShelfの公式配布・ドキュメント・お問い合わせ用リポジトリです。アプリは無料で、ソースコードは公開していません。
>
> TalkShelfはKakao社とは関係のない非公式ツールで、同社が作成・承認したものではありません。

<p align="center"><img src="assets/promo-ja.jpg" alt="TalkShelf：広告の場所を、自分の棚に" width="880"></p>

<p align="center"><img src="assets/banners-en.png" alt="表示例：時計、今月のカレンダー、時計とメモ、カレンダーと画像（ライト・ダーク）" width="860"></p>

## 置けるもの

- **時計と日付**：12時間・24時間表示、秒の表示も選べます
- **カレンダー**：今月か今週、今日に印
- **メモ**：140文字まで。長さに合わせて文字サイズが変わります
- **画像**：PNG、JPEG、HEIC、動くGIF・WebP
- **ふたつに分ける**：欄を半分に分けて左右に1つずつ
- **自動アップデート**：新しいバージョンはアプリ内でそのまま更新（設定 → アップデート）
- アクセントカラー5色、フォント4種類、システムに合わせたライト・ダーク、日本語・韓国語・英語

変更は30秒以内にカカオトークに反映されます。カカオトークを再起動する必要はありません。

<p align="center"><img src="assets/panel-light.png" alt="TalkShelfのパネル（ライト）" width="380">&nbsp;&nbsp;<img src="assets/panel-dark.png" alt="TalkShelfのパネル（ダーク）" width="380"></p>

## インストール

1. DMGを開き、**TalkShelf**をアプリケーションフォルダにドラッグします。Appleの署名と公証を受けたアプリです。
2. メニューバーからTalkShelfを開き、**設定する**をクリックします。
   - macOSが管理者パスワードを一度だけ尋ねます。hostsの項目と小さなバックグラウンドヘルパーを追加するためです。
   - 続いて証明書の信頼設定の変更を確認します。この証明書はお使いのMacで作られ、広告サーバのアドレス1つにだけ使われます。
3. カカオトークを⌘Qで終了し、もう一度開きます。

設定が終わると**ログイン時に起動**がオンになります。TalkShelfが動いている間は、欄に自分の内容が表示されます。TalkShelfが終了していると、欄にはカカオトーク標準の画像が表示され、広告はブロックされたままです。

## しくみ

カカオトークには**一切手を加えません**。TalkShelfがMac上でカカオトークの広告リクエストに、広告の代わりに自分の時計・カレンダー・メモ・画像で応答します。広告はダウンロードされず、欄に宣伝が表示されることもありません。

## インストールされるもの

- `/etc/hosts`の印の付いた項目（バックアップ：`/etc/hosts.talkshelf-backup`）
- 小さなバックグラウンドヘルパー：`/Library/LaunchDaemons/com.ramster.TalkShelf.relay.plist`
- Mac上で作った証明書：ログインキーチェーンの`TalkShelf local (…)`
- 自分の設定・メモ・画像：`~/Library/Application Support/TalkShelf/`

**設定 → 設定を元に戻す…**ですべて削除されます。

## アンインストール

**設定 → 設定を元に戻す…**で、次のどちらかを選びます。

- **広告ブロックを維持**：広告サーバのアドレスはブロックしたままにします。
- **すべて元に戻す**：TalkShelfが追加したhostsの項目を削除します。

どちらを選んでも、バックグラウンドヘルパーと証明書は削除されます。そのあとアプリケーションフォルダからTalkShelfを削除してください。

## プライバシー

解析もアカウントもありません。入力したものや選んだものがMacの外に出ることはありません。このMacのカカオトークとTalkShelfの間の接続のほかは、1日1回ramterstudio.comで新しいバージョンを確認するだけです。設定 → アップデートでオフにできます。

## よくある質問

**カカオトークを改変しますか？** いいえ。Mac上で広告アドレス1つの向き先を変えるだけです。

**欄そのものを消せますか？** できません。その場所と高さはカカオトークが決めています。TalkShelfはそこを代わりに埋めます。

**カカオトークのアップデートで動かなくなったら？**
- カカオトークがTalkShelfの応答を受け付けなくなった場合、欄にはカカオトーク標準の画像が表示され、広告はブロックされたままです。
- Kakao社が広告のアドレスを変えた場合、TalkShelfが更新されるまで広告が再び表示されます。

**使っても大丈夫ですか？** TalkShelfは自分のMac上だけで動く独立した無料ツールです。ご自身の判断でお使いください。

**動作環境：** macOS 26以降（Apple siliconまたはIntel）、Mac版カカオトーク。

## ライセンス

TalkShelfとこのリポジトリの資料の著作権はRamterStudioにあります。詳しくは[LICENSE](LICENSE)をご覧ください。

KakaoTalk（カカオトーク）はKakao社の商標です。本プロジェクトはKakao社とは関係ありません。

---

[RamterStudio](https://ramterstudio.com)が作りました。スタジオのほかのアプリ：[MenuPiP](https://ramterstudio.com/menupip/ja/)、[LumiMax](https://ramterstudio.com/lumimax/ja/)、[Ramter's Vital](https://ramterstudio.com/codex-vitals/ja/)。
