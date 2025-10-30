## ER図対策


矢印の向き
- 2つのエンティティの属性を比べたときに両方に入っている属性を見つける、それが片方の主キーであり、片方の外部キーである
- 外部キーが明らかである場合、矢印の向きは**外部キー**に向けて伸ばすことが確定する
- 意味を考える場合は、外部キーを持っている側が外部キーを複数持つパターンがあるかどうか

>考えるコツはそれぞれから1対多を伸ばして成り立つか。成り立たない場合は1対1になる。また文章を読んで要件を確認するのも大切である。

外部キーが主キーである場合
- 片方が1つ、片方が2つの主キーを持っている場合は2つの主キーを持っている側が基本的に外部キーを兼ねている（逆はパターンを作れないので）
- 念の為意味も考える。
  
外部キーが主キーでない場合（向きが分かっている）
- 1対多 or 1対1の判断だけする
- 外部キーを持っている参照側が、同じ主キーの中で異なる外部キーのパターンがあるか考えて意味的に成り立てばOK
- 取引：取引ID - 発送:発送ID、取引IDの場合、同じ発送に対して複数の取引がいけるか、これは問題文によって1対多または1対1になる

その他
- 主キー及び外部キーは属性に**必ず含まれる**と思って良い
- 上位IDから下位IDを参照するような階層構造には自己参照を用いる
- お互いが逆の矢印を保つ場合もある
- 被参照元の主キー1つに対して、普通は外部キーは1つだが、複数に別れる場合は、矢印も複数になることもある
- 主キー、外部キー、その他の順が一般的だが必ず決まっている訳ではない。主キー、外部キーをまず確認してそれに応じてなければ説明文から探す

> [!IMPORTANT]
> 実際に問題文に書くときは主キーの実線および外部キーの破線を書くのを忘れないようにする

## SELECT 
```sql
SELECT --5
FROM --1
WHERE --2 
GROUP BY --3
HAVING --4
ORDER BY --6
```

`SELECT`：列の抽出
`WHERE`：行の抽出、等結合なら
`INNER JOIN ON`：内結合、外結合 


### 選択
```sql
SELECT 列名1 列名2
FROM 主テーブル
WHERE 列名 = `列名01`
```
> 結合を行わない場合、SELECT文やWHERE文ではテーブル名が不要になる

### 結合


テーブルA 
| 列名1    | 列名2(外部キー) |
| -------- | --------------- |
| ダミー値 | ダミー値        |

テーブルB
| 列名2    | 列名3    |
| -------- | -------- |
| ダミー値 | ダミー値 |

テーブルC
| 列名2    | 列名4    |
| -------- | -------- |
| ダミー値 | ダミー値 |

```sql
SELECT A.列名1 A.列名2 B.列名3
FROM 主テーブル A, 結合テーブル B
WHERE A.列名2 = B.列名2
```
> FROMで並べる、テーブル同士はコンマ必要

```sql
SELECT A.列名1 A.列名2 B.列名3 C.列名4
FROM 主テーブル A
INNER JOIN 結合テーブル B
ON A.列名2 = B.列名2 AND A.列名2 = C.列名4
```

結合条件
> 1番シンプルな結合条件は主テーブルの外部キーと結合テーブルの主キー連結（基本は同じ列名）
> 列名は外部キーでも主キーどちらを選んでも結果は同じだが、通常は外部キーを選択する

SELECTで選ぶ列名
> SELECTの段階では仮想表の列名はA.列名1 A.列名2 B.列名3  みたいになる
> このときSELECTの段階ではA.列名とアクセスするが、最終的な出力は列名だけになる

> 単に外部キー同士を繋げている場合は各列を繋げたいだけなので、選び方も普通に選ぶだけ

`INNER JOIN`
`LEFT OUTER JOIN`
`RIGHT OUTER JOIN`
`FULL OUTER JOIN`


**ONが含まれるのが特徴**
`FROM ~ INNER JOIN ~ ON ~`


### WHERE
```sql
WHERE 列名 IS NULL 
```
```sql
WHERE BETWEEN A ND B
```
```sql
WHERE 列名 IN (A,B,C)
```
```sql
WHERE 列名 LIKE `%文字列%`
WHERE 列名 LIKE `%文字列`
```

### ORDER BY
```sql
ORDER BY 列名
ORDER BY 列名 DESC
```
### HAVING
```
HAVING ~
```

### 副問合せ

```sql
FROM ()
```
各句で()の中身を普通に書いて仮想表を作って渡す


`FROM`：加工した中間表を作って選択および結合するためJOINするため
`WHERE`：他の検索結果を条件にするため
`HAVING`：グループ結果を更に絞るため


社員(id, 氏名, 部門ID, 給与)、部門(id, 部門名)、受注(id, 社員ID, 金額)

`FROM`
```sql
-- 部門ごとの平均給与を先に作って、社員にJOIN
SELECT s.氏名, d.部門名, a.平均給与
FROM 社員 s
JOIN 部門 d ON d.id = s.部門ID
JOIN (
  SELECT 部門ID, AVG(給与) AS 平均給与
  FROM 社員
  GROUP BY 部門ID
) a ON a.部門ID = s.部門ID;
```

`WHERE`
```sql
-- 受注を1件以上持つ社員だけ
SELECT s.id, s.氏名
FROM 社員 s
WHERE EXISTS (
  SELECT 1
  FROM 受注 j
  WHERE j.社員ID = s.id
);
```
副相関問合せ
・SELECTの列に対して、中身が1行ずつ実行される
・副問合せの中でsのように外部の表を参照している場合相関副問合せになる
・EXISTSは導出結果がある場合のみSELECTを実施する
・この場合導出結果自体には意味ない点に注意
> スペルに注意、EXISTSであり、EXITとは違う

`HAVING`
```sql
-- 合計給与が“全社平均給与”を超える部門だけ
SELECT 部門ID, SUM(給与) AS 合計給与
FROM 社員
GROUP BY 部門ID
HAVING SUM(給与) > (
  SELECT AVG(給与) FROM 社員
);
```

### 相関副問合せ
1行ずつ実行する
```sql

```

### WITH句
```sql
WITH 共通テーブル名 (列名1, 列名2)
AS ()
SELECT 列名2, 列名3
FROM 共通テーブル名
WHERE ~
```

### CASE式
```sql
SELECT 列名1,
CASE 
WHEN 列名2 < 20 THEN `20未満` ELSE `20歳以上` END AS 列名3
FROM 社員
```
> 列名の代わりに挿入されており、列名2（例：年齢）の各行に評価され、列名3（例：年代）に変わる

## INSERT UPDATE DELETE 
```sql
INSERT INTO 表名 VALUES(値リスト)

INSERT INTO 表名 問い合わせ（SELECT） 
```

```sql
UPDATE 表名 SET 列名 = 変更値
```

```sql
DELETE FROM 表名
```

## テーブル定義

```sql
CREATE TABLE 表名
```

```sql
CREATE TABLE 表名
(PRIMARY KEY 列名 CHAR(3)  DEFAULT ``)
FOREIGN KEY(列名)
REFERENCES 被参照表(列名) ON DELETE CASCADE
```
> 列制約と表制約がある

> 表明(列名)という書き方二注意する

`PRIMARY KEY`
`FOREIGN KEY`
`UNIQUE`

`NO ACTION`
`RESTRICT`
`CASCADE`
`SET DEFAULT`

```sql
DROP TABLE -- 削除
ALTER TABLE --　定義変更
```

## ビュー
```sql
CREATE VIEW 表明
```

## アクセス権限
```sql
GRANT 権限リスト[SELECT | INSERT UPDATE] ON 表名 TO 利用者リスト
```
> SELECT(契約ID，暗証番号)とすると参照する列も制限可能

```sql
GRANT ALL PRIVILEGES ON 表名 TO 利用者リスト
```

```sql
REVOKE *** ON 表名 TO 利用者リスト
```
> GRANTと同じ

## 埋込みSQL
```sql
EXEC SQL DECLARE カーソル名 CURSOR FOR 
SELECT ~ 
EXEC SQL OPEN カーソル名;
~
```

## 集合演算
```sql
SELECT * FROM A UNION ALL SELECT * FROM B 
```

`UNION`
`UNION ALL`
`INTERSECT`
`EXPECT`
`CROSS JOIN`

```sql
SELECT 日付, SUM(金額) AS 純売上
FROM (
  SELECT 日付, 金額        FROM 売上
  UNION ALL
  SELECT 日付, -金額       FROM 返品   -- 返品はマイナス
) A
GROUP BY 日付
ORDER BY 日付;
```

下記みたいに紛らわしいのもあるので注意
```sql
FROM
  (SELECT ... GROUP BY キャンペーン種別) CK
JOIN
  (SELECT ... GROUP BY キャンペーン種別) UK
ON CK.キャンペーン種別 = UK.キャンペーン種別
```

## その他
SQLにおけるCRUDは
INSERT
SELECT
UPDATE
DELETE
が対応している