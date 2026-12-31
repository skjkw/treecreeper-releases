# Treecreeper

キーボードで操作する、Windows 用のファイルマネージャーです。このリポジトリでは配布だけを行っています。ソースコードは公開していません。

## 使い始める

1. [Releases](https://github.com/skjkw/treecreeper-releases/releases) から `Treecreeper-版-x64.msi` をダウンロードします。
2. 実行してインストールします。管理者の権限は要りません。

Windows 11（x64）で使えます。発行元の署名がないため、Windows の警告が出ることがあります。

更新はアプリの中で `U` を押すと確認できます。

## ダウンロードしたファイルを確かめる

`SHA256SUMS` に各ファイルの SHA-256 があり、[minisign](https://jedisct1.github.io/minisign/) で署名しています。

```
minisign -V -P RWSdPfJGRvhdLfbz+0cOviiz9ayQQ5hiYS/S6tx3kgAueV+qykMBQDtb -m SHA256SUMS
```

PowerShell では、次のコマンドで表示される値を `SHA256SUMS` の値と比べます。

```
Get-FileHash Treecreeper-0.1.0-x64.msi
```

## ライセンス

無償で使えます。無断での転載、再配布、改変はできません。詳しくは [LICENSE.txt](LICENSE.txt) にあります。使用しているソフトウェアのライセンスは、各リリースの `LICENSES.html` にあります。
