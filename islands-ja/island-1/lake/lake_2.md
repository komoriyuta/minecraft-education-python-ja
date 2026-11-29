### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# Pythonの島1 ― 湖：目標2

```template
agent
```

## 目標2へ進もう @showdialog

今度は、左にある2つ目の金のブロックまで動かせるかな？

木の上にあるよ。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-1/lake/target_2.jpg)

## 目標2

`||agent:agent.move(DIRECTION, DISTANCE)||` で、木の上の金のブロックまで進ませよう。

```python
agent.move(FORWARD, 1)
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
