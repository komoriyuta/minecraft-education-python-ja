### @explicitHints true

# 課題2：犬のごはんを作ろう

```python
blocks.place()
```

## 手順1

**犬1** には、リストにある4種類の食べ物をあげます。最初の4つの `blocks.place()` で、リストの項目を順番に使うように番号を変えましょう。機械が用意した食べ物をチェストから取り出し、犬1にあげます。

### ~ tutorialhint

持っているアイテムを落とすには、キーボードの **Q** キーを押します。

## 手順2

**犬2** には、リストの食べ物にビタミンを足します。`append()` を使って、変数 **Vitamins** をリストの末尾に追加しましょう。最後の `blocks.place()` も、追加したビタミンの場所を使うように変えます。機械が用意した食べ物を、犬2にあげましょう。

## 手順3

**犬3** には、牛肉を入れないごはんを作ります。`pop()` を使って、リストから **Beef**（牛肉）を取りのぞきましょう。用意できた食べ物を、犬3にあげます。

### ~ tutorialhint

`pop()` のかっこの中には、取りのぞく項目の **番号** を入れます。名前ではありません。番号は0から数えます。

```template
Bone = world(-21, 45, -31)
Beef = world(-21, 45, -29)
Chicken = world(-21, 45, -27)
Biscuit = world(-21, 45, -25)
Vitamins = world(-21, 45, -23)
// ここから下の案内を、自分のコードに置きかえよう
Dog_Food=[Bone, Beef, Chicken, Biscuit]
// appendで変数Vitaminsをリストの末尾に足そう｜手順 2
// popでBeefの項目をリストから取りのぞこう｜手順 3

blocks.place(REDSTONE_BLOCK, Dog_Food[0])
// 下のリストの番号を変えよう｜手順 1
blocks.place(REDSTONE_BLOCK, Dog_Food[0])
// 下のリストの番号を変えよう｜手順 1
blocks.place(REDSTONE_BLOCK, Dog_Food[0])
// 下のリストの番号を変えよう｜手順 1
blocks.place(REDSTONE_BLOCK, Dog_Food[0])
// 下のリストの番号を変えよう｜手順 2
blocks.place(REDSTONE_BLOCK, Dog_Food[0])
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
