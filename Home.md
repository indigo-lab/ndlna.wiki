# 技術情報

主にリンクセットの作成過程についての情報

## 1.sameAs リンクセット

### 1-1. 方針

2015年11月のハッカソン実施当時は Web NDL Authorities の人物リストを取得した上で
DBpedia Japanese の名前、年齢を頼りに名寄せ作業をしていたが、
その後の調査で VIAF のダンプデータから VIAF と NDL、 VIAF と Wikipedia Japanese との対応が得られることがわかったので
こちらをソースとしてリンクセットの作成作業をした。

### 1-2. VIAF データの取得

以下のページにて VIAF Dataset が提供されている。

* <http://viaf.org/viaf/data/>

このページ内の **viaf-[yyyymmdd]-links.txt.gz** のようなファイル名を含む URL が、
VIAF Identifier と NDL/Wikipedia の対応を記述したデータとなっている。

* 随時更新が行われているので、常にダウンロードページで最新の URL を確認すること
* このダンプデータは 2016-01 時点のもので 600Mbytes 弱のファイルサイズがあるので注意
* ライセンスは [ODC-by 1.0](http://opendatacommons.org/licenses/by/1.0/) であることに注意


### 1-3. VIAF データからのリンクセット作成

ファイルフォーマットは以下のような TSV ファイルである。

```
$ gunzip -c viaf-yyyymmdd-links.txt.gz | grep ja.wikipedia | head
http://viaf.org/viaf/100433538  Wikipedia|http://ja.wikipedia.org/wiki/小和田哲男
http://viaf.org/viaf/101568826  Wikipedia|http://ja.wikipedia.org/wiki/三木のり平
http://viaf.org/viaf/102552721  Wikipedia|http://ja.wikipedia.org/wiki/中島竦
http://viaf.org/viaf/10268916   Wikipedia|http://ja.wikipedia.org/wiki/リチャード・ヤルドゥミアン
http://viaf.org/viaf/10643494   Wikipedia|http://ja.wikipedia.org/wiki/ヘルマン・レーヴィ

$ gunzip -c viaf-yyyymmdd-links.txt.gz | grep NDL | head -5
http://viaf.org/viaf/100232568  NDL|00460534
http://viaf.org/viaf/100232612  NDL|00476146
http://viaf.org/viaf/100318770  NDL|00444782
http://viaf.org/viaf/100433538  NDL|00063824
http://viaf.org/viaf/101013029  NDL|01065385

```

VIAF の URI をキーとして Wikipedia (ja) と NDL の対応関係を作り、
適切な URI になるように整形すｒことで、 NDL と DBpedia のリンクセットを作成できた。

```
<http://id.ndl.go.jp/auth/entity/00063824> <http://www.w3.org/2002/07/owl#sameAs> <http://ja.dbpedia.org/resource/小和田哲男> .
<http://id.ndl.go.jp/auth/entity/00043292> <http://www.w3.org/2002/07/owl#sameAs> <http://ja.dbpedia.org/resource/三木のり平> .
<http://id.ndl.go.jp/auth/entity/00053517> <http://www.w3.org/2002/07/owl#sameAs> <http://ja.dbpedia.org/resource/中島竦> .
<http://id.ndl.go.jp/auth/entity/00062052> <http://www.w3.org/2002/07/owl#sameAs> <http://ja.dbpedia.org/resource/尾上久雄> .
<http://id.ndl.go.jp/auth/entity/00073385> <http://www.w3.org/2002/07/owl#sameAs> <http://ja.dbpedia.org/resource/副島種典> .

...
```

### 1-4. 人物によるフィルタリング

上記のリンクセットは NDL と DBpedia の任意のリソースを関連付けているが、
当初目標は「人物」のリンクセットであったため、不要なトリプルを取り除く必要がある。

NDL の人物は (NDL Authorities の SPARQL Endpoint)[http://id.ndl.go.jp/information/sparql/] に
以下の SPARQL を実行することで得られるので、この URI 群によってフィルタリングを行った。

```
SELECT ?s WHERE { ?s a <http://xmlns.com/foaf/0.1/Person> . }
```

* 上記 SPARQL endpoint は一度のクエリーで上限100件と設定されている
* 実際には OFFSET を変更して繰り返しデータ取得する必要があることに注意

## 2. knows リンクセット

sameAs リンクセットと DBpedia Japanese が同じ SPARQL Endpoint に入っているものと仮定すると、
knows リンクセットは以下の SPARQL の実行結果を整形することで得られる。

```
SELECT ?ndl1 ?ndl2 WHERE {
  ?ndl1 owl:sameAs ?dbp1 .
  ?ndl2 owl:sameAs ?dbp2 .
  ?dbp1 dbpedia-owl:wikiPageWikiLink ?dbp2 .
}
```

* 実際には双方のデータセットは同じエンドポイントには入っていないので、工夫が必要
* ?ndl1 knows ?ndl2 だが、必ずしも ?ndl2 knows ?ndl1 ではない場合もある
* 公開中のリンクセットは ?ndl1 knows ?ndl2 であれば ?ndl2 knows ?ndl1 となるように双方向化している



