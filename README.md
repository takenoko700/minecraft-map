
### 説明（About用・1行）

> Minecraft Bedrock（統合版）ワールドをブラウザで閲覧できる、uNmINeD製Webマップ

### README用

```markdown
# minecraft-map

Minecraft Bedrock ワールド「Bedrock level」のWebマップです。
[uNmINeD](https://unmined.net/) で生成したタイル画像を、ブラウザ上で拡大・縮小・スクロールして見られます。

インストールやビルドは不要で、静的ファイルだけで動きます。

## 動かし方

### 1. ダウンロード
右上の `Code > Download ZIP` で落として解凍するか、cloneします。

```bash
git clone https://github.com/taniniya/minecraft-map.git
cd minecraft-map
```

### 2. 開く
`index.html` をブラウザで開けば表示されます。

表示されない場合は、ローカルサーバー経由で開いてください。

```bash
python -m http.server 8000
# ブラウザで http://localhost:8000 を開く
```

GitHub Pagesを有効化すれば、そのままURLで公開もできます。

## 更新方法
ワールドを更新したら、uNmINeDでWebマップを再生成し、生成ファイルをこのリポジトリに上書きしてpushしてください。

## カスタムマーカー
`custom.markers.js` の `isEnabled: false` を `true` に変えると、任意の座標にピンを追加できます。
