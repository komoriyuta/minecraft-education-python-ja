### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 図書館

```template
if (agent.check_book_on_shelf(FORWARD) === ){
    player.say("本を見つけたよ！")
} else {
    player.say("")
}
```

```customts
/**
 * 図書館で使う命令です。
 */
namespace agent {
    /**
    * 指定した方向の本棚に、魔法の本があるか調べます。
    */
    //% block="本棚に魔法の本がある %direction"
    //% direction.defl=FORWARD
    export function check_book_on_shelf(direction: SixDirection): boolean {
        let block = agent.inspect(AgentInspection.Block, direction)
        if (block == DEAD_BRAIN_CORAL_BLOCK) {
            return true
        }
        return false
    }

    /**
     * 魔法の本がある本棚に印をつけます。
     */
    //% block="本棚に印をつける %direction"
    //% direction.defl=FORWARD
    export function mark_book(direction: SixDirection){
        if(direction === FORWARD){
            agent.place(BACK)
        }else{
            player.say("本棚への印は、エージェントの前につけてね")
        }
    }
}
```

```ghost
for (let count = 0;count < 5;count++){
    if (agent.check_book_on_shelf(FORWARD)){
        agent.mark_book(FORWARD)
    }
    agent.move(UP, 1)
}
```

## 魔法の本を探そう @showdialog

魔法使いが必要としている本を、図書館で探そう。

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-3/library/shelves.jpg)

## 本棚を調べよう
本棚がたくさんあって、どれも同じに見えるね。どうすれば本を見つけられるかな？

*図書館のウィロー：「特別な関数 ``||agent:agent.check_book_on_shelf(DIRECTION)||`` を用意したよ。**if** の条件に使えます。その棚に探している本があれば True、なければ False を返すよ」*

**エージェントを見つけて、目の前の本棚を調べるコードを完成させよう。**

```spy
if (agent.check_book_on_shelf(FORWARD) == true){
    player.say("本を見つけたよ！")
} else {
    player.say("ここには本がなかったよ！")
}
```

## 縦1列の本棚を調べよう

ここにはなかったね。``||loops:for||`` を使って、ほかの本棚をまとめて調べよう！

**縦1列の本棚の数を数え、さっきのコードを for でくりかえして全部調べよう。**

```diffspy
if (agent.check_book_on_shelf(FORWARD) == true){
    player.say("本を見つけたよ！")
} else {
    player.say("ここには本がなかったよ！")
}
---------------------------------------
for (let count = 0; count < 5; count++){
    if (agent.check_book_on_shelf(FORWARD) == true){
        player.say("本を見つけたよ！")
    } else {
        player.say("ここには本がなかったよ！")
    }
    agent.move(UP, 1)
}
```

## 本棚に印をつけよう

本が見つかったら、取り出してもらえるように、その棚に印をつけよう。

もう1つの関数 ``||agent:agent.mark_book(DIRECTION)||`` を、本が見つかった棚に使ってね。

**if の中に加えて、本が見つかったときに実行しよう。**

## 本を受け取ろう

印をつけたら、図書館の人に話しかけて本を取ってもらおう。忙しい人なので、正しい棚か確認してね。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.1
```
