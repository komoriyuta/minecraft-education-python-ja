### @explicitHints true
# 課題2：洗濯をしよう

```python
for i in range(2):
pass
agent.collect_all()
agent.move(FORWARD, 5)
agent.drop_all(FORWARD)
agent.turn(LEFT)

```

## 手順1

**パート1：** エージェントに汚れた洗濯物を拾わせ、前へ進んで機械に入れましょう。**左に20回** まわして洗い、きれいになった洗濯物を回収します。機械から出たら、汚れた洗濯物があった場所の反対側に置きましょう。

## 手順2

**パート2：** 一連の動きを **3回** 行い、3回分の洗濯をしましょう。コード全体を囲む `for` のくり返しを追加します。

### ~ tutorialhint

内側と外側のくり返しには、`i` と `j` のように別々の変数名を使います。何行かをまとめて字下げするには、その行を選んで **Tab** キーを押します。

```template
// ここから下の案内を、自分のコードに置きかえよう
// くり返し2を書こう（3回）｜パート 2
agent.collect_all()
agent.move(FORWARD, 7)
agent.drop_all(FORWARD)
// くり返し1を書こう｜パート 1
// エージェントを左に20回まわそう｜パート 1
// くり返し1はここまで
// エージェントのまわりのアイテムをすべて拾おう｜パート 1
// エージェントを後ろへ動かそう｜パート 1
// 持ち物をすべて左へ落とそう｜パート 1
// くり返し2はここまで
```

[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
