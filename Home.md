Welcome to the vue2-foundation-webpack wiki!



vscode設定で必ず行うこと
command + , → html.formatで検索

## html.format.wrapAttributes
vscodeのhtml-format設定を下記のように設定しておくとhtml部分が見やすくなる
```
    "html.format.wrapAttributes": "force-expand-multiline",
```

コードも読みやすくなるのでおすすめ。


https://bit.ly/3h1lWsY

> 属性を折り返します。

設定値は以下の通り。デフォルトは`auto`。

- ```
  auto
  ```

  : Wrap when the line length is exceeded

  - 行の長さが最大文字数を超えたときに折り返す

- ```
  force
  ```

  : Wrap all attributes, except first

  - 2つ目の属性から折り返す

- ```
  force-aligned
  ```

  : Wrap all attributes, except first, and align attributes

  - 2つ目の属性から折り返し、属性の並びを揃える

- ```
  force-expand-multiline 
  ```
  : Wrap all attributes

  - 全ての属性を折り返す、ただし属性が1つだけの場合は折り返さない

