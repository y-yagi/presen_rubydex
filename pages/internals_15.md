---
zoom: 0.85
---

# Rubyオブジェクトの生成

* グラフは全体が繋がっているので、1つのノードから辿るとすべてのノードに行き着く
  * 全部をRubyのオブジェクトにすると、グラフ全体がRubyのメモリに載ってしまう
* なので、Ruby側のオブジェクトはGraphへの参照とIDだけを持つハンドルになっている

```c
// ext/rubydex/handle.h
typedef struct {
    VALUE graph_obj; // Ruby Graph object to keep it alive
    uint64_t id;     // Canonical ID mapping to a DeclarationId, DefinitionId, UriId, etc.
} HandleData;
```

* 実際にアクセスされた時に、IDを使ってRust側からデータを取ってくる
  * 何をメモリに載せるかは使う側が決められる
