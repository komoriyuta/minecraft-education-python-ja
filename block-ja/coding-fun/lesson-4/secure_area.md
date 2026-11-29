### @preferredEditor blocks
### @codeStart players set @s makecode 0
### @codeStop players set @s makecode 1

### @hideIteration true 
### @explicitHints 1


# 安全な場所を作ろう

## ステップ1
**オークのフェンス** を作ろう。エージェントが **右** にフェンスを置き、じゃまな物をこわしてから前へ進むようにしてね。長さ **17ブロック** のフェンスを作ります。

#### ~ tutorialhint
ブロックを置くのは **右**、こわすのは **左** にしてね。

```blocks
player.onChat("fence", function () {
    agent.setItem(OAK_FENCE, 64, 1)
    for (let index = 0; index < 17; index++) {
            }
})
```
```ghost
player.onChat("fence", function () {
    agent.setItem(OAK_FENCE, 64, 1)
    for (let index = 0; index < 17; index++) {
        agent.place(RIGHT)
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
})
``` 


```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
