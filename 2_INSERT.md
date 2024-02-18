# INSERT

このページではINSERT文に関する利用方法について説明したページになっている。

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

## Insert

カラムを限定することなくINSERT文を作成したい場合は、以下のようにする。

```go
fsb.Insert().Into(pk.Table("users")).Value(1, "test")

// SINSERT INTO users VALUES(1, 'test');
```

カラムを限定する場合は

```go
fsb.Insert("id").Into(pk.Table("users")).Value(1)

// INSERT INTO users(id) VALUES(1);
```

### バルクインサート

複数レコードを一括でinsertしたい場合は

```go
fsb.Insert("id").Into(pk.Table("users")).Value(1).Value(2)

// INSERT INTO users(id) VALUES(1), (2)
```

のみとなっている。
今後の対応として配列でうけれるようにすることは検討中である。
