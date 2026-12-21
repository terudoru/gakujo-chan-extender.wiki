x64 の Ubuntu 22.04 以降と Debian 12 以降を対象にしています。

| 使う環境 | ファイル |
|---|---|
| Ubuntu、Debian | `.deb` |
| Fedora、Arch Linux など | `.tar.gz`、`.AppImage` |

## deb

```sh
sudo apt install ./MoreBetterGakujo-vX.Y.Z-linux-amd64.deb
```

## tar.gz

1. 必要なライブラリと日本語フォントを入れる。日本語フォントがないと文字が表示されない

   ```sh
   # Fedora
   sudo dnf install gtk3 webkit2gtk4.1 libsecret google-noto-sans-cjk-fonts
   # Arch Linux
   sudo pacman -S gtk3 webkit2gtk-4.1 libsecret noto-fonts-cjk
   ```

   Ubuntu と Debian で使う場合は、`libgtk-3-0`、`libwebkit2gtk-4.1-0`、`libsecret-1-0` が必要
2. `MoreBetterGakujo-vX.Y.Z-linux-x64.tar.gz` を展開し、フォルダの中の `morebettergakujo_flutter` を起動する
3. アプリ一覧とドックにアイコンを登録するには、展開したフォルダで `bash install-desktop-entry.sh` を実行する

フォルダを移動したら、3 をもう一度実行します。登録を消すには `bash install-desktop-entry.sh --uninstall` を使います。

## AppImage（v0.80.0 から）

`MoreBetterGakujo-vX.Y.Z-linux-x86_64.AppImage` に `chmod +x` で実行権限を付けて起動します。FUSE がない環境では `--appimage-extract-and-run` を付けます。

- glibc 2.35 以降（Ubuntu 22.04、Debian 12、Fedora など）が必要
- GTK と WebKitGTK は同梱している。GPU ドライバー、日本語フォント、Secret Service は、使っている環境のものを使う
- 日本語入力には、OS 側で IBus または Fcitx 5 と日本語入力エンジンを設定する
- 音声出力には PulseAudio またはその互換サービスを使う
- H.264 や AAC を使った MP4・M4V・M4A は再生できない
- デスクトップに登録されないため、終了後に通知からアプリを開くことはできない
- 同梱の WebKitGTK を更新するには、新しい AppImage に差し替える

## パスワードの保存とキーリング

パスワードの保存と Google ログインには、稼働中の Secret Service（GNOME Keyring、KWallet など）が必要です。

- キーリングがロックされていると、起動時にロック解除の画面が出る
- キャンセルしても「このまま使う」で使え、初回セットアップも開く。「再試行」でもう一度解除できる
- ロックされたまま使うと、設定と保存先はアプリを閉じるまでしか残らない

## ダウンロード

保存機能をオフにしたときなど、アプリが取り込まないダウンロードは、システムで指定されたダウンロード先に保存されます。指定がなければホームフォルダに入ります。

ダウンロード中は、ウィンドウの下にファイル名、進捗、「キャンセル」が表示されます。終わると、保存先のフォルダ名と「開く」に変わります。

## 期限の通知

アプリを開いている間、デスクトップの通知サービスを通じて提出期限を知らせます。

- GNOME では、表示済みの通知はアプリを閉じても残り、クリックするとアプリが開く。tar.gz 版では `install-desktop-entry.sh` での登録が必要
- ほかのデスクトップでは、終了後に通知が残るか、クリックできるかは通知サービスによる

## 操作

| 操作 | キー |
|---|---|
| 再読み込み | F5、Ctrl+R |
| 印刷 | Ctrl+P、ページの背景を右クリックして「印刷」 |
| ページ内検索 | Ctrl+F |
| 戻る、進む | Alt+←、Alt+→ |
| 拡大、縮小 | Ctrl+=、Ctrl+-、Ctrl+ホイール、ピンチ |
| 元の大きさに戻す | Ctrl+0 |

- Cookie は再起動後も残る
- 二重に起動すると、起動済みのウィンドウが前面に出る
- メニュー、ダイアログ、設定画面を開いている間、背後のページは静止画になる
- ページがカメラ、マイク、位置情報、通知の許可を求めると確認ダイアログが出る。答えはアプリを閉じるまで保たれる。アプリ側のダイアログが開いているときは、閉じたあとに出る

## 画面が出ないとき

- WebKit を起動できないと、原因を説明する画面が出る。ライブラリの不足や、データフォルダに書き込めないことが原因なら、直してから「再試行」を押す
- 仮想マシンなどでページが白くなるのを防ぐため、WebKit の DMA-BUF レンダラーは既定で無効にしている。`WEBKIT_DISABLE_DMABUF_RENDERER` を自分で設定すると、そちらが優先される
