# UPDATE

このページではUPDATE文に関する利用方法について説明したページになっている。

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

## Update

UPDATE分はSetメソッドでカラムと対応する値を指定する

```go
fsb.Update(pk.Table("users")).Set("name", "test")

// UPDATE users set name = 'test'
```

### 複数カラムのとき

複数カラムに関しては

```go
fsb.Update(pk.Table("users")).Set("id", 2).Set("name", "test")

// UPDATE users set id = 2, name = 'test'
```

また、以下のような連想配列による設定も可能になっている。

```go
um := map[string]interface{}
um["id"] = 2
um["name"] = "test"

fsb.Update(pk.Table("users")).SetMap(um)

// UPDATE users set id = 2, name = 'test'
```

### Where句の利用

Where句を使う場合は以下のようにWhereメソッドを利用する。

```go
fsb.Update(pk.Table("users")).Set("name", "test").Where(pk.Eq("id", 1))

// UPDATE users set name = 'test' where id = 1
```

また、以下のようにも利用できるようにする。

```go
user := pk.Table("users")

fsb.Update(users).Set(user.Col("name"), "test").Where(pk.Eq(user.Col("id"), 1))

// UPDATE users set users.name = 'test' where users.id = 1
```

AS句が利用されても適応される想定はSELECT文の時と同じになります。

```go
user := pk.Table("users").AS("u")

fsb.Update(users).Set(user.Col("name"), "test").Where(pk.Eq(user.Col("id"), 1))

// UPDATE users AS u set u.name = 'test' where u.id = 1
```

### 未対応事項に関して

UPDATE条件にSELECT文を利用するケースは現在未対応になっています。
今後のアップデート次第で対応していく予定です。
