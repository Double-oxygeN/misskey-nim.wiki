## 目的

* コードの読みやすさを維持し，ライブラリとしての品質を保障するため

## コーディングスタイル

### コメント

* ライブラリを構成するファイルは，先頭にライセンスヘッダを明記する．
  * テストファイル，設定ファイルには不要．
* ライブラリ利用者が利用できるルーチンについては，ドキュメンテーションコメントを書く．
* ドキュメンテーションコメントは
  * 3 人称・単数・直説法・現在時制の動詞から始める．
  * 大文字から始める．
  * 文章形式で記述する．
* 識別子はインラインコードで記述する．（例：`MisskeyClient`, `request`）
* コード例は，実行可能な場合は必ず `runtimeExample` で記述し，コードブロックで直接記述しない．
* 未対応の箇所がある場合は `# TODO: ` に続けて未対応となっている理由を示す．
* コメント行の下にインデントレベルの等しいコードが続く場合，間に空行を入れない．
  * 空行を入れないと不自然なコメントについては，挿入位置が適切かどうか検討する．

### ルーチン

* 命名規則は[命名規則](#命名規則)に従う．
* 引数間の区切り文字は原則として `;`（セミコロン）を用いる．
* 実装部分がコメント行を除いて 48 行以上ある場合は，以下の事項を検討する：
  * 複数のルーチンで分割できないかどうか．
  * マクロで共通化できないかどうか．

### 変数・定数・引数・フィールド

* 命名規則は[命名規則](#命名規則)に従う．
* 変数宣言の優先順位は `const` &gt; `let` &gt; `var` とする．
* 大域変数は可能な限り用いない．
* 型推論により型が省略できる場合は省略する．
* 変数宣言は同一セクション内で可能な限りまとめる．

```nim
# NG
let a = getSomeValue()
let b = getAnotherValue()

# OK
let
  a = getSomeValue()
  b = getAnotherValue()
```

* 同じ型のフィールド・引数の定義は，意味上の関連ごとにまとめる．
  * 関連性を明示するため．
  * 型を変更する場合に，少ない手数で変更できるようにするため．

```nim
# Not recommended
type
  Stats = tuple
    notesCount: Natural
    originalNotesCount: Natural
    driveUsageLocal: Natural
    driveUsageRemote: Natural

# Not recommended
type
  Stats = tuple
    notesCount, originalNotesCount, driveUsageLocal, driveUsageRemote: Natural

# Recommended
type
  Stats = tuple
    notesCount, originalNotesCount: Natural
    driveUsageLocal, driveUsageRemote: Natural
```

## 命名規則

* 原則キャメルケースとする．
  * ルーチン名，変数名，引数名，フィールド名は小文字から開始する．（例：`newMisskeyClient`）
  * 型名，型変数名は大文字から開始する．（例：`MisskeyClient[T]`）
  * 略語は 2 文字目以降は小文字とする．（例：*post JSON* → `postJson`, *JSON node* → `JsonNode`）
* 冠詞はすべて省略する．
* 慣例のある一時変数（例：シーケンスの添字 `i`，型変数名 `T`）を除いて，役割が理解できる命名を心がける．
