### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @explicitHints true
### @hideIteration true
# 課題2：作物を植える場所

```python
blocks.place()
```
# 課題2：作物を植える場所

## 手順1

5つの変数 `location1` ～ `location5` の座標を見て、それぞれにどの作物があるか調べましょう。`blocks.place()` を5つ書き、その場所に合わせて **PUMPKIN**（カボチャ）か **MELON_BLOCK**（スイカ）を置きます。左上のボタンでコード画面を半分の幅にすると、座標を見ながら書けます。

### ~ tutorialhint

`blocks.place(作物の種類, 場所の変数)` の形で書きます。説明用の日本語の部分には、実際の定数名や変数名を入れてね。

```template
location1 = world(-24, 40, -18)
location2 = world(-31, 40, -11)
location3 = world(-28, 40, -16)
location4 = world(-25, 40, -13)
location5 = world(-31, 40, -17)
// ここから下の案内を、自分のコードに置きかえよう

// location1にブロックを置こう
// location2にブロックを置こう
// location3にブロックを置こう
// location4にブロックを置こう
// location5にブロックを置こう

```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
