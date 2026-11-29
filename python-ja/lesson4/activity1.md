### @explicitHints true
### @hideIteration true
# 課題1：動物を正しいおりへ

```python
blocks.place()
mobs.spawn()
world(0, 0, 0)
```

## 手順1

ワールド内の動物を **左から右** の順に並べた、**My_list** というリストを作りましょう。すでにある `mobs.spawn()` のあとに、同じ命令を **4つ** 足します。おりの看板を見て、それぞれの動物を出す場所を決めましょう。

### ~ tutorialhint

リストの番号は **0** から始まります。最初の項目は `[0]`、2番目は `[1]` です。

```template
location1 = world(-2, 40, -11)
location2 = world(-2, 40, -5)
location3 = world(-8, 40, -0)
location4 = world(-13, 40, -5)
location5 = world(-13, 40, -11)
// ここから下の案内を、自分のコードに置きかえよう

// 動物のリストを作ろう

mobs.spawn(My_list[0], location1)
// リストの3番目の動物をlocation2に出そう
// リストの5番目の動物をlocation3に出そう
// リストの2番目の動物をlocation4に出そう
// リストの4番目の動物をlocation5に出そう
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
