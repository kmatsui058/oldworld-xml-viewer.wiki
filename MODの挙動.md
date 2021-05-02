ドイツ語翻訳MODがあったので参考にしてみる
- 基本はDocuments\My Games\OldWorld\Translationsに言語ごとtext-**.xmlを置けばよい
```
	<Entry>
		<zType>TEXT_CHARACTER_TITLE_KING</zType>
		<Translation><![CDATA[<masculine_0>König<feminine>Königin<end> {0_name}]]></Translation>
	</Entry>
```
こんな感じ
- text-**.xml系じゃなくXMLに直接書き込まれてるものもあるっぽい。これはmodsフォルダに置く
  - こっち置いたら動かなくなった。不要になったっぽい？Translationsだけあれば大丈夫っぽい
