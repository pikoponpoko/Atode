# Android版（TWA）

本番の PWA（https://atode.pikoponpoko.workers.dev/）を Trusted Web Activity で包んだ APK です。
`shareTarget` により、Android の共有メニューに Atode が表示されます。中身は Web 版そのものなので、Web 版を更新しても APK の再ビルドは不要です。

## 署名鍵

- Dropbox の `/Atode Android 署名鍵/` に保管しています（Base64 化したキーストアと、パスワードを記載した README.txt）。リポジトリには入れません
- エイリアスは `atode`、SHA-256 は `41:5B:FB:32:…:2E:A7:DF`（全体は `/.well-known/assetlinks.json` を参照）
- 鍵を失うと、以後のアップデートを上書きインストールできなくなります

## ビルド（クラウド環境「Atode」）

dl.google.com への通信が許可された環境で実行します。

```bash
# Android SDK
mkdir -p ~/android-sdk/cmdline-tools && cd ~/android-sdk/cmdline-tools
curl -sO https://dl.google.com/android/repository/commandlinetools-linux-9862592_latest.zip
unzip -q commandlinetools-linux-*.zip && mv cmdline-tools latest
yes | latest/bin/sdkmanager --licenses
latest/bin/sdkmanager "platforms;android-36" "build-tools;35.0.0"

# プロジェクト生成（@bubblewrap/core）
mkdir ~/bw && cd ~/bw && npm i @bubblewrap/core
node -e '
const {TwaGenerator,TwaManifest,ConsoleLog}=require("@bubblewrap/core");
const m=new TwaManifest(require(process.argv[1]));
new TwaGenerator().createTwaProject(process.argv[2],m,new ConsoleLog("gen"));
' <リポジトリ>/android/twa-manifest.json ~/twa

# ビルドと署名
cd ~/twa && echo "sdk.dir=$HOME/android-sdk" > local.properties
./gradlew assembleRelease --max-workers=1
BT=~/android-sdk/build-tools/35.0.0
$BT/zipalign -f -p 4 app/build/outputs/apk/release/app-release-unsigned.apk aligned.apk
$BT/apksigner sign --ks atode-android.keystore --ks-key-alias atode \
  --ks-pass pass:<パスワード> --key-pass pass:<パスワード> --out Atode-<version>.apk aligned.apk
```

- Maven Central が 429 を返すことがあるので、失敗したら少し待って `./gradlew` を再実行します
- 再ビルド時は `appVersionCode` を 1 つ上げます。同じ鍵と同じ `packageId` なら旧版に上書きインストールされ、旧版を手動でアンインストールする必要はありません

## URL バーを表示しない設定

署名鍵の SHA-256 フィンガープリントを `/.well-known/assetlinks.json` に記載し、本番に公開しています。一致しないと、アプリ上部に URL バーが表示されます。
