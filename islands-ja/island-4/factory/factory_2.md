### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 工場 ― 課題2
飛行船を直そう

```template
while (agent == ) {
    // 上の while を完成させよう
    // ステップ1
    agent.move(FORWARD, 1)

    // ステップ2
    while (agent.inspect(AgentInspection.BLOCK, DOWN) == AIR) {
        agent.move(DOWN, 1)
    }

    // ステップ3
    agent.collect_all()

    // ステップ4
    while (agent.get_position().get_value(Axis.Y) != 157) {
        agent.move(UP, 1)
    }

    // ステップ5
    agent.set_slot(1)
    agent.place(DOWN)
}
```

## 残りも自動で直そう
1か所直せたね。これまでのコード全体を大きな `while` に入れ、残りも自動で直してみよう。

**外側の while は、`||agent:agent.inspect||` で調べた `FORWARD` のブロックが `AIR` の間くりかえすようにしてね。**
```python
agent.inspect(AgentInspection.BLOCK, DIRECTION)
```

- `DIRECTION`：置く方向です。FORWARD（前）、BACK（後ろ）、LEFT（左）、RIGHT（右）、UP（上）、DOWN（下）が使えます。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
