- 概ねroot.entryに素直に収まってる
- ところどころ配列になってるけど、DictionaryについてはPairという括りでくくられてる
```xml
		<aiRating>
			<Pair>
				<zIndex>RATING_COURAGE</zIndex>
				<iValue>2</iValue>
			</Pair>
			<Pair>
				<zIndex>RATING_DISCIPLINE</zIndex>
				<iValue>2</iValue>
			</Pair>
		</aiRating>
```
RDBにするなら中間テーブルが必要。ぶっちゃけめんどくさい。

- subject.xmlはcommentがついてる
```xml
		<RelationUs comment="Has this SubjectRelationship with the Player."/>
		<RelationLeader comment="Has this SubjectRelationship with the Leader."/>
```

案：ユーザー情報や翻訳部分だけRDB化して、他はXMLのまま使った方が楽そう？