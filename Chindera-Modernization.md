Welcome to the chindera wiki!

## What's this ?

- [珍寺大道場](http://www.chindera.com/)という古典HPが時代に取り残されつつあるので、少しだけマシな代物にしようという試みです。
- ここではその取組を記録していきます。

## タスク

### htmlファイルをShift-JISからUTF-8へ置換

- まずWindowsでzipに固めた珍寺大道場.zipを取得して解凍。
  - しかしMac環境で安直にunzipすると文字化けが酷いことに。
  - そこで[ここ](https://qiita.com/takc923/items/d1646bd3254ea0ff5634)を参考にunarをDL。
- 次に全てのhtmlファイルをnkf -wで全ファイルをUTF-8化する。
  - しかし単純な`nkf -w --overwrite *.html`では`too many arguments`で怒られる。
  - そこで`find . -name "*.html" | xargs -n 64 nkf -w --overwrite`でxargsを使って64個ずつ処理するとうまくいく。
- しかしこれだけではブラウザで表示したときに文字化けしてしまうので、文字コードを指定する。
  - htmlファイル中の`charset=Shift_JIS`を`charset=UTF-8`に置換する。
  - さらに古いファイルには`charset=x-sjis`という邪悪な記述があるので、これも全てUTF-8化する。これでOK。

### ファイル名に規則性をもたせる

- 現状のファイル名は具体的に3種類に分けられる
  1. (都道府県名)-(地名).html + (都道府県名)-(地名)(ナンバリング).jpg
  1. (都道府県名)(地名).html + (都道府県名)(地名)(ナンバリング).jpg
  1. (地名).html + (地名)(ナンバリング).jpg
- 方針としてはii., iii.をi.に寄せていく。
- ii.に関してはハイフンを追加するだけなので、今後頑張って修正する。
- iii.に関しては地名から都道府県名を参照する能力が必要となるため、小嶋独観による協力が必要。

#### fukuoka-sasaguriナンバリング問題

- fukuoka-sasaguriのjpgファイルのナンバリングが狂っている。以下2種類。
  - fukuoka-sasaguri[0-1][0-9].[0-1][0-9].jpg
  - fukuoka-sasaguri[0-1][0-9]. ([0-1][0-9]).jpg
- renameの置換が最初の1回のみという性質を利用し、`rename "s/\./-/;" fukuoka-sasaguri*\.jpg`を実行。
- あとカッコは頑張って置換する。

### ディレクトリ名一覧リストを作成する

- 上記の（地名）に相当するディレクトリ名一覧のリストを作成する。

### ディレクトリ名一覧リストのディレクトリを作成し、そこにファイル一式をぶっこむPythonスクリプトを書く

### 各都道府県のディレクトリを作成し、対応する都道府県一式をぶっこむ