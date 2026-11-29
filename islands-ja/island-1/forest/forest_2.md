### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# Pythonの島1 ― 森の課題2

```template
agent
```

## リンゴを集めよう @showdialog
木の上にはニコルと、鳥のマービンがいたよ。マービンはおなかがすいて、動けないみたい。リンゴを取りに行こう！
![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-1/forest/cover2.png)
はしごを下りてエージェントを探そう。準備ができたら、最初のリンゴを取りに行くよ！

## リンゴのそばへ行こう
まずエージェントをリンゴのとなりに動かそう。方向は上（UP）、下（DOWN）、左（LEFT）、右（RIGHT）、前（FORWARD）、後ろ（BACK）が使えるよ。
`||agent:agent.move||` と笛を使って、取りたいリンゴのそばまで動かそう。


```python
agent.move(DIRECTION, BLOCKS)
```


## リンゴを取る準備 @showdialog
下の写真のように、エージェントをリンゴのとなりに置いてね。
![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-1/forest/agent_before_pick.png)

## リンゴを取ろう
リンゴの前に着いたら、`||agent:agent.destroy||` で、その方向のブロックをこわせるよ。
```python

agent.destroy(DIRECTION)

```
- `DIRECTION`：こわす方向です。FORWARD（前）、BACK（後ろ）、LEFT（左）、RIGHT（右）、UP（上）、DOWN（下）が使えます。


## 残りも集めよう
1つ取れたね！ あと4つ集めよう。
まわりを探して4つ取れたら、ニコルのところへ戻ってね。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
