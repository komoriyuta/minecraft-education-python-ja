### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# Pythonの島1 ― 鉱山

```template
agent
```

## がけの石炭を掘ろう @showdialog
がけのふちにある石炭を掘ろう！
鉱山の人が行けない場所へ、ニコルとマービンが運んでくれたよ。エージェントで鉱石を掘れるかな？
![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-1/mine/cover.png)

## エージェントを動かそう
石炭のそばまで来たね。エージェントを飛ばして、鉱石の前へ動かそう。
石炭鉱石の前にエージェントを動かすコードを書こう。

```python
agent.move(DIRECTION, BLOCKS)
```
## 石炭を掘る準備 @showdialog
下の写真のように、エージェントを石炭鉱石の前に置いてね。
![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-1/mine/agent_coal.png)


## 石炭を掘ろう
ブロックをこわして、石炭を集めよう！
エージェントの前にある石炭のブロックをこわそう。

```python
agent.destroy(DIRECTION)
```
- `DIRECTION`：こわす方向です。FORWARD（前）、BACK（後ろ）、LEFT（左）、RIGHT（右）、UP（上）、DOWN（下）が使えます。

## 残りも集めよう
あと2つだよ！ 戻りたいときはニコルに話しかけてね。ただし、途中で戻ると最初からやり直しになります。
終わったら、マービンが鉱山の人のところまで運んでくれるよ。やってみよう！
**残り2つの石炭も掘ろう！**

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
