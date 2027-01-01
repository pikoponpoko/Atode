# Android版（TWA）

本番の PWA（https://atode.pikoponpoko.workers.dev/）を Trusted Web Activity で包んだ APK。
`shareTarget` により、Android の共有メニューに Atode が表示される。中身は Web 版そのものなので、Web 版を更新すれば APK の再ビルドは不要。

## ビルド（Windows PC）

[Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap) を使う。初回は JDK と Android SDK を `~/.bubblewrap` に自動インストールする。

```powershell
mkdir $HOME\atode-android; cd $HOME\atode-android
copy <リポジトリ>\android\twa-manifest.json .
npx @bubblewrap/cli update --skipVersionUpgrade
npx @bubblewrap/cli build
```

- 署名鍵は `$HOME\atode-android.keystore`（エイリアス `atode`）。リポジトリには入れない。鍵を失うと上書きインストールできなくなる
- 再ビルド時は `appVersionCode` を 1 つ上げる（同じ鍵・同じ `packageId` なら旧版に上書きされ、旧版の手動アンインストールは不要）
- 成果物 `app-release-signed.apk` を GitHub Releases の `android-v<appVersionName>` に添付する

## URL バーを出さない設定

署名鍵の SHA-256 フィンガープリントを `/.well-known/assetlinks.json` に書き、本番に公開する。
フィンガープリントは `npx @bubblewrap/cli fingerprint list` または `keytool -list -v -keystore $HOME\atode-android.keystore` で確認できる。
一致しないと、アプリ上部に URL バーが表示される。
