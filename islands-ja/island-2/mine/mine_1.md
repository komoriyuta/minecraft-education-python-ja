### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 鉱山 ― 課題1

```customts
/**
 * 鉱山で使う命令です。
 */
namespace agent {
    /**
    * エージェントの下の地面が不安定なら True を返します。
    */
    //% block="エージェントの下の地面が不安定"
    export function check_ground_unstable(): boolean{
        const agent_pos = agent.getPosition()
        if (positions.equals(agent_pos, world(88, 146, 167))){
            return true
        }
        return false
    }

    /**
     * エージェントの下の地面が不安定なことを知らせます。
     */
    //% block="地面の危険を知らせる"
    export function alert(){
        if(agent.check_ground_unstable()){
            player.say("地面がくずれそうだよ！")
            agent.destroy(DOWN)
        }else{
            player.say("ここは安定しているみたい。別の場所へ動かして調べてね。")
        }
    }
}
```

```ghost
player.say("")
agent.check_ground_unstable()
agent.alert()
agent.move(FORWARD, 1)
```

## 地面がくずれないか調べよう @showdialog

地面が一部くずれてしまったよ。エージェントで1ブロックずつ、安全か調べよう。

鉱山の人は、まわりの地面もくずれないか心配しているよ。空にうかべるエージェントなら安全に調べられます。1つずつ確認しよう。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-2/mine/cover1.jpg)

## 地面を調べよう

地面が不安定か調べる特別な関数 ``||agent:agent.check_ground_unstable()||`` を、鉱山の人が用意してくれたよ。

この関数は、次の値を返します。

- **True**：エージェントの下の地面が不安定です。
- **False**：エージェントの下の地面は安定しています。

**``||player:player.say()||`` で結果を表示して、地面が安全か調べよう。**
```spy
player.say(agent.check_ground_unstable())
```

## 危険を知らせよう

もう1つの特別な関数は ``||agent:agent.alert()||`` です。

不安定な地面を見つけたときに実行しよう。

**`if` を使って、不安定な地面が見つかったときに `alert()` を実行するプログラムを作ろう。**

```spy
if (agent.check_ground_unstable()){
    agent.alert()
}
```

## 砂利の場所を調べよう
``||agent:agent.move()||`` を加えて、砂利の上を1ブロックずつ移動しよう。

**実行するたびに、エージェントが `FORWARD`（前）へ進むようにしよう。**

## 砂利を全部調べよう
コードができたら、砂利を1つずつ調べて、不安定な場所を探そう。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
