---
zoom: 0.85
---

# ID

* Document・Declaration・DefinitionなどのIDは、それぞれの値のハッシュ(8バイト)になっている

```text
Document     hash(uri)                       hash("file:///foo.rb")
Declaration  hash(完全修飾名)                hash("Foo::Bar")、hash("Foo#method()")
Definition   hash(uri + オフセット + 名前)   hash("file:///foo.rb", 42, "Foo")
```

* グラフの辺はすべてこのIDで繋がっている
  * 文字列の比較なしにO(1)で引ける
  * グラフの一部を切り出しやすい
* 実装は[`rust/rubydex/src/model/ids.rs`](https://github.com/Shopify/rubydex/blob/main/rust/rubydex/src/model/ids.rs)
