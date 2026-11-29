### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0


# Pythonの島1 ― 農場

```template
// ここから下にコードを書こう
agent
```

## 農作業をしてみよう @showdialog
エージェントで土を耕し、種をまいて農家の人を手伝おう。種はもうエージェントの持ち物に入っているよ！

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-1/farm/farm.jpg)

## エージェントを動かそう
耕す場所がわかるように、畑に3つの目印があるよ。
`||agent:agent.move(DIRECTION, 1)||` で、目印の1つまでエージェントを動かそう。
`1` を、動かしたいブロック数に変えてね。
```python
agent.move(LEFT, 3)
```


## 土を耕そう
土を耕すと、種を植えられるようになります。`||agent:agent.move(FORWARD, 1)||` などで土の真上へ移動し、耕そう。
エージェントで土を耕す命令は `||agent:agent.till(DIRECTION)||` だよ。


```python
agent.move(LEFT, 3)
agent.till(DOWN)
```

## 種を植えよう
土を耕すと、目印が白くなるよ。
次は `||agent:agent.place(DIRECTION)||` で種を植えよう。


```python
agent.move(LEFT, 3)
agent.till(DOWN)
agent.place(DOWN)
```

## 残りの種も植えよう
1つ植えられたね。残りの2か所にも種を植えよう。
農家の人が置いた目印を探してね。


```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
