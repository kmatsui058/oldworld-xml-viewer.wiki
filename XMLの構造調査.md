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

- 一部tripleがある
```xml
		<SubjectRelations>
			<Triple>
				<First>2</First>
				<Second>SUBJECTRELATION_SPOUSE_OF</Second>
				<Third>1</Third>
			</Triple>
			<Triple>
				<First>3</First>
				<Second>SUBJECTRELATION_FAMILY_SAME</Second>
				<Third>2</Third>
			</Triple>
		</SubjectRelations>
```

- subject.xmlはcommentがついてる
```xml
		<RelationUs comment="Has this SubjectRelationship with the Player."/>
		<RelationLeader comment="Has this SubjectRelationship with the Leader."/>
```

- improvament-event.xmlはsubpairまで出てくる
```xml
		<aaiTerrainYieldModifier>
			<Pair>
				<zIndex>TERRAIN_TUNDRA</zIndex>
				<SubPair>
					<zSubIndex>YIELD_IRON</zSubIndex>
					<iValue>-20</iValue>
				</SubPair>
			</Pair>
		</aaiTerrainYieldModifier>
		<aaiHeightYieldModifier>
			<Pair>
				<zIndex>HEIGHT_HILL</zIndex>
				<SubPair>
					<zSubIndex>YIELD_IRON</zSubIndex>
					<iValue>50</iValue>
				</SubPair>
			</Pair>
		</aaiHeightYieldModifier>
```
例外は以上で終わりっぽい

- Pairが使われてるところ、ざっくり40カ所以上
 - 全部中間テーブル作るのは非現実的では？

案：ユーザー情報や翻訳部分だけRDB化して、他はXMLのまま使った方が楽そう？