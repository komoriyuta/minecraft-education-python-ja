### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 森

```customts
namespace agent {
    /**
     * エージェントの前の木材を集めます。
    */
    //% block="前の木材を集める"
    export function harvest(): void {
        let inspect = agent.inspect(AgentInspection.Block, FORWARD);
        if (inspect === STONE) {
            agent.destroy(FORWARD)
            agent.drop(FORWARD, 2, 1)
        } else if (inspect === 18) {  // 葉
            agent.destroy(FORWARD)
            agent.drop(FORWARD, 1, 1)
        }
    }

    /**
    * 前に鳥の巣があれば True、なければ False を返します。
    */
    //% block="前に鳥の巣がある"
    export function is_nest(): boolean {
        let inspect = agent.inspect(AgentInspection.Block, FORWARD)
        if (inspect === STONE) {
            return true
        }
        return false
    }

    /**
    * エージェントを次の場所へ動かします。
    */
    //% block="次の場所へ進む"
    export function next_location(): void {
        // 21はスノーゴーレムの番号です
        mobs.spawn(21, world(166, 153, 220))
    }
}
```

```ghost
player.say(agent.is_nest())
if (agent.is_nest()){
    agent.harvest()
}
agent.next_location()
```


## 森の木材を集めよう @showdialog

島の森はこい霧に包まれて、木材を集めるのがとてもむずかしくなっているよ。

TJが、エージェントで木材を集めてほしいと言っているよ。集めた木の一部は **はしご作り** に使えます。

木には鳥が巣を作っているよ。じゃまをしないように、**気をつけて** ね！

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-2/forest/ForestCover.png)

## はじめに @showdialog

この森で使えるように、TJが特別な関数を用意してくれたよ。

- ``||agent:agent.is_nest()||``：前に鳥の巣があると `True`、なければ `False` を返します。

- ``||agent:agent.harvest()||``：前の木材をそっと取り、地面に落とします。

- ``||agent:agent.next_location()||``：次の枝へエージェントを動かします。

## ステップ1

TJが枝のすぐ前にエージェントを動かしてくれたよ。見えなくても、その枝に巣があるか調べよう。

``||agent:agent.is_nest()||`` を使うと、巣があれば `True`、普通の木材なら `False` が返ってきます。

**``||player:player.say()||`` で結果を表示して、前に巣があるか調べよう。**

```spy
player.say(agent.is_nest())
```

## ステップ2

次は ``||agent:agent.is_nest()||`` を ``||logic:if||`` と組み合わせ、前のブロックが巣かどうかで処理を変えよう。

巣があるときはそのままにして、``||agent:agent.next_location()||`` で次の場所へ進もう。

**``||agent:agent.is_nest()||`` が `True` のとき、次の場所へ進む ``||logic:if||`` を作ろう。**

```spy
if(agent.is_nest()){
    agent.next_location()
}
```

## ステップ3

次は ``||logic:else:||`` を加え、巣ではないときは木材を取って、次の場所へ進むようにしよう。

**作った ``||logic:else:||`` の中に ``||agent:agent.harvest()||`` を入れよう。**
**木材を取ったあとも、次の場所へ進むのを忘れないでね！**

## ステップ4

コードができたら、必要な木材が集まるまで何度か実行しよう。鳥の巣はこわさないでね！

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
