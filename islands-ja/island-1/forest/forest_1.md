### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# Pythonの島1 ― 森の課題1

```template
agent
```

## 木に登ろう @showdialog
エージェントでこわれたはしごを直して、木の上の煙を調べよう。

マーカスが、エージェントにはしごを入れてくれたよ。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-1/forest/cover.png)

## はしごまで進もう
まず `||agent:agent.move(DIRECTION, BLOCKS)||` で、はしごのところまで動かそう。
```python
agent.move(FORWARD, 1)
```

## はしごを直そう
木にかかっているはしごを直していこう。
ブロックは `||agent:agent.place(DIRECTION)||` で置けるよ。
`||agent:agent.place||` を加えて、エージェントの前（`FORWARD`）にはしごを置こう。
```python
agent.move(FORWARD, 1)
agent.place(FORWARD)
```

## 残りも直そう
1つ直せたね。上にも、はしごが足りない場所があるみたい。
`||agent:agent.move||` と `||agent:agent.place||` で、もう1つ置いて道をつなごう。

## できあがり
はしごを登って、煙の正体を調べよう！

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
