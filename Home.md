# Markdigのコードリーディング

## 抽象構文木ノードの型（ざっくり）

- `MarkdownObject` : ベースクラス
  - `Block` : ブロック要素
    - `ContainerBlock` : 子ブロックを持てる（リストなど）
    - `LeafBlock` : 子ブロックを持てない末端のブロック（引用など）
  - `Inline` : インライン要素（ハイパーリンクなど）
    - `ContainerInline` : 子を持てる（強調など）
    - `LeafInline` : 子を持てない末端（コード要素など）

## ブロック要素

- `BlockParser` を保持する。
  - `BlockProcessor` の中で使う。
  - 特段 `Block` 派生クラスで使用しているようには見えないので不要か？



## インライン要素

- 親インライン要素、前後の兄弟インライン要素を自身で管理する。
- 親インラインは最初の子と最後の子のみ参照を持つ。
- `ContainerInline` は `LeafBlock` への参照を持つこともある。
  - 階層構造は `ContainerBlock` (1..\*) ⇒ `LeafBlock` (1..1) ⇒ `ContainerInline` (1..\*) ⇒ `LeafInline` (1..1) か？

