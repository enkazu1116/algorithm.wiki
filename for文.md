## 配列
zigで配列を作成し、一度for文で出力してみる。

### 配列定義
```zig
const input: []const []const u8 = &.{ "eat", "tea", "tan", "ate", "nat", "bat" };
```

### 出力
```zig
// strs: ["eat", "tea", "tan", "ate", "nat", "bat"]
for (strs) |c| {
    std.debug.print("cの値は{s}\n", .{c});
}
```

出力結果は、想定通り配列の各要素がcに渡されている。
```zsh
cの値はeat
cの値はtea
cの値はtan
cの値はate
cの値はnat
```
