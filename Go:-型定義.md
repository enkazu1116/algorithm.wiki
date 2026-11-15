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

