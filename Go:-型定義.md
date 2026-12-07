GoのTips・書き方などをまとめる。

## 配列
```go
var arr [5]int

// 初期化
arr := [5]int{1, 2, 3, 4, 5}

// 推論を用いる場合
arr := [...]int{1, 2, 3, 4, 5}
```

## HashSet
Goには、標準でHashSetを定義する関数がないので自前で作成する必要がある。
```go
// valueを空のstructとして宣言
setA := make(map[int]struct{})

setA[1] = struct{}{}
if _, ok := setA[1]; ok {

}

// valueをboolとして宣言
setB := make(map[int]bool)

setB[1] = true
if setB[1] {

}
```
[参考記事](https://zenn.dev/smartshopping/articles/5feb3666ba40b2#hashmap%2Fhashset)

## map
```go
// mapの作成
m := make(map[int]int) // 型は適宜

// keyから値を取得
fmt.Printf("setから値を取得: %d\n", set[int(remainder)])
```

## 文字列: String
Goのstringは `read-only`なbyteのスライス
フォーマットを保持していない。

[参考記事](https://qiita.com/masachoco/items/9f4e02d351288d48e49d)がとても有益。
つまり、文字列は内部的には数値で扱われておりそれぞれの文字列は、数値でどのように表されるのか決まっている。
Code Pointで16進数で表現されているそう。

### 比較
文字列内の並び順を含めず、一致しているか比較するためには、以下のいずれかで比較する。
- rune
- byte

文字列の並び順も含めて完全に一致するかを比較したい場合は

```go
s1 := "hoge"
s2 := "hoge"

// 以下のいずれかで比較する
if s1 == s2 { return true }
return strings.Compare(s1, s2)
```
**注意点**

byteで比較する場合は、文字を表すbyteをまとめて読まないと正しい文字として認識できない。

[参考](https://zenn.dev/takotako/articles/54a4a8f2bcef45)を見ると、byteスライスでキャストするのが好ましいとのこと。
内部的には1文字ずつデコードして、rune単位で走査するためインデックスが飛ぶそう。(AIの回答)

検証したコードは #check1のコミットを参照。
