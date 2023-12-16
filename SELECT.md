# SELECT

このページではSELECT文に関する利用方法について説明したページになっている。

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

## Select

*でSELECT文を作成したい場合は、Select関数を使用する。


```go
fsb.Select().From(fsb.Table("users"))

// SELECT * FROM users;
```

カラムを限定する場合は

```go
fsb.Select("id").From(fsb.Table("users"))

// SELECT id FROM users;
```

### Where

Where句は利用する場合は、Where関数を宣言する。
Where関数は、From関数の後にWhere句関数を利用することを推奨する。
Where関数内ではExpressionsで宣言した条件を設定できる。

```go
fsb.Select()
  .From(fsb.Table("users"))
  .Where(
    fsb.Eq("id", 1)
  )

// SELECT * FROM users WHERE id = 1
```

複数条件がある場合は、ExpressionsにAND、OR条件も用意していているの活用すれば可能となっている。

AND条件の場合は

```go
fsb.Select()
  .From(fsb.Table("users"))
  .Where(
    fsb.Gt("id", 1)
    .AND(fsb.Eq("name", "test"))
  )

// SELECT * FROM users WHERE id > 1 AND name = 'test'
```

OR条件を利用する場合は、

```go
fsb.Select()
  .From(fsb.Table("users"))
  .Where(
    fsb.Gt("id", 1)
    .AND(
      fsb.Eq("name", "test")
      .OR(fsb.Eq("name", "test2"))
    )
  )

// SELECT id, name FROM users WHERE id > 1 AND (name = 'test' OR name = "test2")
```

### Joinに関して

SQLのJoinの種類に応じて以下の関数を用意している。

- INNER JOIN
  - InnerJoin()
- LEFT (OUTER) JOIN
  - LeftJoin()
- RIGHT (OUTER) JOIN
  - RightJoin()
- FULL (OUTER) JOIN
  - FullJoin()
- CROSS JOIN
  - CrossJoin()
  - CROSS JOINは結合条件が不要なので設定できないようにする。

利用し方は基本同じのためInnerJoin関数で主な利用方法を説明する

#### Inner Join

Inner Joinを利用したい場合は、InnerJoin関数を宣言する。
Inner Joinを使う場合はInnerJoin関数をFrom関数のあとに利用することを推奨とする。

```go
fsb.Select(
    "users.id",
    "users.name",
    "tokens.token",
  )
  .From(fsb.Table("users"))
  .InnerJoin(fsb.Table("tokens"), fsb.Eq("tokens.user_id", "users.id"))
  

/*
  SELECT 
    users.id,
    users.name,
    tokens.token
  FROM users
  INNER JOIN tokens on
    tokens.user_id = users.id
*/
```

同じSQLになるが、Table構造体を利用した次の書き方もできる。

```go
u := fsb.Table("users")
t := fsb.Table("tokens")

fsb.Select(
    u.Col("id"),
    u.Col("name"),
    t.Col("token")
  )
  .From(u)
  .InnerJoin(t, k.Eq(t.Col("user_id"), u.Col("id")))

/*
  SELECT 
    users.id,
    users.name,
    tokens.token
  FROM users
  INNER JOIN tokens on
    tokens.user_id = users.id
*/
```

TableにAS句を使って命名する場合には以下の挙動となる。
構造体として利活用できれば都度の宣言確認などは不要になる。

```go
u := fsb.Table("users").As("u")
t := fsb.Table("tokens").As("t")

fsb.Select(
    u.Col("id"),
    u.Col("name"),
    t.Col("token")
  )
  .From(u)
  .InnerJoin(t, k.Eq(t.Col("user_id"), u.Col("id")))

/*
  SELECT 
    u.id,
    u.name,
    t.token
  FROM users AS u
  INNER JOIN tokens AS t on
    t.user_id = u.id
*/
```

#### Left Join

Left Joinを使う場合はLeftJoin関数を宣言する。
LeftJoin関数は、From関数のあとに利用することを推奨とする。
記載としてはSelect関数のあとであれば利用可能です。

```go
fsb.Select(
    "users.id",
    "users.name",
    "tokens.token",
  )
  .From(fsb.Table("users"))
  .LeftJoin(fsb.Table("tokens"), fsb.Eq("tokens.user_id", "users.id"))
  

/*
  SELECT 
    users.id,
    users.name,
    tokens.token
  FROM users
  LEFT JOIN tokens on
    tokens.user_id = users.id
*/
```

同じSQLになるが、Table構造体を利用した次の書き方もできる。

```go
u := fsb.Table("users").As("u")
t := fsb.Table("tokens").As("t")

fsb.Select(
    u.Col("id"),
    u.Col("name"),
    t.Col("token")
  )
  .From(u)
  .LeftJoin(t, k.Eq(t.Col("user_id"), u.Col("id")))

/*
  SELECT 
    u.id,
    u.name,
    t.token
  FROM users AS u
  LEFT JOIN tokens AS t on
    t.user_id = u.id
*/
```

#### Right Join

Right Joinを使う場合はRightJoin関数を宣言する。
RightJoin関数は、From関数のあとに利用することを推奨とする。

```go
fsb.Select(
    "users.id",
    "users.name",
    "tokens.token",
  )
  .From(fsb.Table("users"))
  .RightJoin(fsb.Table("tokens"), fsb.Eq("tokens.user_id", "users.id"))
  

/*
  SELECT 
    users.id,
    users.name,
    tokens.token
  FROM users
  RIGHT JOIN tokens on
    tokens.user_id = users.id
*/
```

同じSQLになるが、Table構造体を利用した次の書き方もできる。

```go
u := fsb.Table("users").As("u")
t := fsb.Table("tokens").As("t")

fsb.Select(
    u.Col("id"),
    u.Col("name"),
    t.Col("token")
  )
  .From(u)
  .RightJoin(t, k.Eq(t.Col("user_id"), u.Col("id")))

/*
  SELECT 
    u.id,
    u.name,
    t.token
  FROM users AS u
  RIGHT JOIN tokens AS t on
    t.user_id = u.id
*/
```

#### Full Join

Full Joinを使う場合はFullJoin関数を宣言する。
FullJoin関数は、From関数のあとに利用することを推奨とする。

```go
fsb.Select(
    "users.id",
    "users.name",
    "tokens.token",
  )
  .From(fsb.Table("users"))
  .FullJoin(fsb.Table("tokens"), fsb.Eq("tokens.user_id", "users.id"))
  

/*
  SELECT 
    users.id,
    users.name,
    tokens.token
  FROM users
  FULL JOIN tokens on
    tokens.user_id = users.id
*/
```

同じSQLになるが、Table構造体を利用した次の書き方もできる。

```go
u := fsb.Table("users").As("u")
t := fsb.Table("tokens").As("t")

fsb.Select(
    u.Col("id"),
    u.Col("name"),
    t.Col("token")
  )
  .From(u)
  .FullJoin(t, k.Eq(t.Col("user_id"), u.Col("id")))

/*
  SELECT 
    u.id,
    u.name,
    t.token
  FROM users AS u
  FULL JOIN tokens AS t on
    t.user_id = u.id
*/
```

#### Cross Join

Cross Joinを使う場合はCrossJoin関数を宣言する。
CrossJoin関数は、From関数のあとに利用することを推奨とする。

```go
fsb.Select(
    "users.id",
    "users.name",
    "tokens.token",
  )
  .From(fsb.Table("users"))
  .LeftJoin(fsb.Table("tokens"))
  

/*
  SELECT 
    users.id,
    users.name,
    tokens.token
  FROM users
  CROSS JOIN tokens
*/
```

同じSQLになるが、Table構造体を利用した次の書き方もできる。

```go
u := fsb.Table("users").As("u")
t := fsb.Table("tokens").As("t")

fsb.Select(
    u.Col("id"),
    u.Col("name"),
    t.Col("token")
  )
  .From(u)
  .CrossJoin(t, k.Eq(t.Col("user_id"), u.Col("id")))

/*
  SELECT 
    u.id,
    u.name,
    t.token
  FROM users AS u
  CROSS JOIN tokens AS t
*/
```

### Order by

Order byのはOrder関数によって可能になる。
Order関数はFrom関数のあとに記載することを推奨とする。
なお、デフォルトはASCでの並び替えになる。

```go
fsb.Select()
  .From(fsb.Table("users")).
  Order("id")

fsb.Select()
  .From(fsb.Table("users")).
  Order("id").Asc()

// SELECT * FROM users ORDER BY id ASC
```

DESCで並べたい場合は、Order関数のあとにDesc関数を実行することで可能になる。

```go
fsb.Select()
  .From(fsb.Table("users")).
  Order("id").Desc()

// SELECT * FROM users ORDER BY id DESC
```

さらに、1関数で並びまで指定できるOrderA、OrderDe関数もある。

```go
fsb.Select()
  .From(fsb.Table("users")).
  OrderA("id")

// SELECT * FROM users ORDER BY id ASC

fsb.Select()
  .From(fsb.Table("users")).
  OrderDe("id")

// SELECT * FROM users ORDER BY id DESC
```

複数カラムによる並び替えの場合は、関数の引数の順番が守られる。

```go
fsb.Select()
  .From(fsb.Table("users")).
  Order("id", "name").ASC()

// SELECT * FROM users ORDER BY id, name ASC
```

昇順、降順が混じる場合も、関数の実行順が守られる。
このため、宣言順には注意してください。

```go
fsb.Select()
  .From(fsb.Table("users")).
  Order("id").ASC().Order("name").Desc()

fsb.Select()
  .From(fsb.Table("users")).
  OrderA("id").OrderDe("name")

// SELECT * FROM users ORDER BY id　ASC, name DESC
```

Order関数においても、Table構造体を利用した宣言も有効になっており、
AS句を利用する場合では有効に利用できる。

```go
u := fsb.Table("users").As("u")
t := fsb.Table("tokens").As("t")

fsb.Select(
    u.Col("id"),
    u.Col("name"),
    t.Col("token")
  )
  .From(u)
  .InnerJoin(t, k.Eq(t.Col("user_id"), u.Col("id")))
  .Order(u.Col("name"), t.Col("token"))

/*
  SELECT 
    u.id,
    u.name,
    t.token
  FROM users AS u
  INNER JOIN tokens AS t on
    t.user_id = u.id
  ORDER BY u.name, t.token
*/
```

### Limit

Limitを利用したい場合は、Limit関数を実行する。
Limit関数をFrom関数あとに実行することを推奨とする。
Limitのデフォルト数値は設けてないので、上限値の宣言は必ず行ってください。

```go
fsb.Select()
  .From(fsb.Table("users")).
  Limit(5)


// SELECT * FROM users LIMIT 5
```

### Offset

Offsetを利用したい場合は、Offset関数を実行する。
Offset関数はFrom関数のあとに実行することを推奨とする。
Offsetのデフォルト数値は設けてないので、オフセットする値は必ず宣言して実行してください。

```go
fsb.Select()
  .From(fsb.Table("users")).
  Offset(5)

// SELECT * FROM users OFFSET 5
```

### Group By

Group Byを利用したい場合は、Group関数を実行する。
Group関数はFrom関数のあとに実行することを推奨とする。
Group byの利用は以下を想定している。

```go
fsb.Select("name")
  .From(fsb.Table("users")).
  Group("name")

// SELECT name FROM users GROUP BY name
```

複数のカラムを使ったGroup Byを利用したい場合は、Group関数内の引数を追加すればよい。
このときに宣言した順番でグルーピングを行うので、宣言順には注意してください。

```go
fsb.Select("id", "name")
  .From(fsb.Table("users")).
  Group("name", "id")

// SELECT id, name FROM users GROUP BY name, id
```

Group関数においても、Table構造体を利用した宣言は有効になっており、
特にAS句を利用した場合には有効となっている。

```go
u := fsb.Table("users").As("u")
t := fsb.Table("tokens").As("t")

fsb.Select(
    u.Col("name"),
    t.Col("token")
  )
  .From(u)
  .InnerJoin(t, k.Eq(t.Col("user_id"), u.Col("id")))
  .Group(u.Col("name"), t.Col("token"))

/*
  SELECT 
    u.id,
    u.name,
    t.token
  FROM users AS u
  INNER JOIN tokens AS t on
    t.user_id = u.id
  GROUP BY u.name, t.token
*/
```

### Having

Havingを利用したい場合は、Having関数を利用する。
Having関数はFrom関数のあとに宣言することを推奨とする。
Having関数の引数は、Expressionsを利用する。
利用に関しては、Group関数は必須とはなっていない。


```go
fsb.Select("name")
  .From(fsb.Table("users")).
  Group("name").
  Having(fsb.Like("name", "%t%"))

// SELECT name FROM users GROUP BY name HAVING name LIKE '%t%'
```


```go
fsb.Select()
  .From(fsb.Table("users")).
  Having(fsb.Like("name", "%t%"))

// SELECT * FROM users HAVING name LIKE '%t%'
```
