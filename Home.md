## Markdigのコードリーディング

### 抽象構文木ノードの型（ざっくり）

- `MarkdownObject` : ベースクラス
  - `Block` : ブロック要素
    - `ContainerBlock` : 子ブロックを持てる（リストなど）
    - `LeafBlock` : 子ブロックを持てない末端のブロック（引用など）
  - `Inline` : インライン要素（ハイパーリンクなど）
    - `ContainerInline` : 子を持てる（強調など）
    - `LeafInline` : 子を持てない末端（コード要素など）
