# DELETE

このページではDELETE、TRUNCATE文に関する利用方法について説明したページになっている。

## 前提設定

説明のため以下の構造をもつTableがあることとする。
users、tokensというTableがあり、usersはtokensに1:Nの関係にある。

```sql
CREATE TABLE users (
  id int,
  name varchar(10)
)

CREATE TABLE tokens (
  id int,
  user_id int REFERENCES users.id,
  token varchar(10)
)
```

を想定する

## Delete

DELETE文の基本宣言は以下のようにしている。

```go
fsb.DELETE(pk.Table("users"))

// DELETE FROM users
```

### Where句の利用

WHERE句の利用は

```go
pk.DELETE(pk.Table("users")).WHERE(pk.Eq("users.id"), 1)

// DELETE FROM users WHERE users.id = 1
```

としている。WHEREメソッドの引数に関してはSELECT文と同じになっている。

### 未対応事項に関して

SELECT文を使った対象抽出に関しては現時点では未対応です。
今後の機能追加として対応予定です。

## Truncate

TRUNCATE文の基本宣言は以下のようになっている。

```go
pk.TRUNCATE(pk.Table("users"))

// TRUNCATE TABLE users
```
