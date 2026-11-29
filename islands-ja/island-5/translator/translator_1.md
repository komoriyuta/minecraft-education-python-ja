### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# 情報を読み解こう

```customts
/**
 * コンピューターの情報を読み解く命令です。
 */
//% color=purple weight=100 icon="\uf002" block="望遠鏡"
namespace telescope {
    /**
    * 望遠鏡に decode 関数を実行させます。
    */
    //% block="望遠鏡の信号を読み解く"
    export function decode_signals(): void {
        // MakeCodeの型の制約に合わせ、オブジェクトのキー参照の代わりにこの方法を使います
        const index_key = [ORANGE_CONCRETE_POWDER, MAGENTA_CONCRETE_POWDER, LIGHT_BLUE_CONCRETE_POWDER, YELLOW_CONCRETE_POWDER]
        const index_value = ["a", "b", "c", "d"]
        // decode() が返す予定の値
        const list_of_numbers: number[] = [1, 2, 4, 3, 2, 1]

        let counter = 0  // Counter used for checking how far we're through the message

        for(let bit_index = 0; bit_index < list_of_numbers.length; bit_index++){
            const bit = list_of_numbers[bit_index]
            const inspect = agent.inspect(AgentInspection.Block, FORWARD)
            // ブロックを調べる
            const block_key_index: number = index_key.indexOf(inspect)
            let block = "Z"
            if (block_key_index >= 0){
                block = index_value[block_key_index]
            }

            counter++
            const num = decode(block)  // Runs user's decode

            if (num === undefined) {
                throw "数が返っていないよ。関数を直すか、ビット入力をリセットして試してね。"
            }
            player.say(`読み取った値：${num}`)

            if (num !== bit) {
                player.say("値が違うみたい。確認してね！")
                throw "値が違うみたい。関数を直すか、ビット入力をリセットして試してね。"
            } else {
                if (counter === 6) {  // If we recieve the last bit
                    player.say("データが全部そろったよ。課題クリア！")
                    player.say("データ：1, 2, 4, 3, 2, 1")
                    loops.pause(1000)
                } else { // Load next bit
                    player.say("次の値を読み込み中")
                }
                mobs.spawn(21, world(1007, 150, 132))  // 21 is a Snow Golem
            }
            loops.pause(1000)
        }
        mobs.spawn(21, world(1014, 148, 132))  // 21 is a Snow Golem
    }
}
```

```template

// decode 関数を動かすため、この行はコードの最後に残してね！
telescope.decode_signals()
```

## 入力された情報を変換しよう @showdialog

**ジョリーン**：「*コンピューター研究所へようこそ。宇宙からの信号を受け取る角度を計算するプログラムを作ったよ。出てくるデータを読み解くのを手伝ってくれるかな？*」

![課題の場所と操作の見本](https://raw.githubusercontent.com/CausewayDigital/Minecraft-EE-MakeCode/refs/heads/master/tutorials/python-islands/island-5/translator/cover.jpg)

## ステップ1

研究所から、エージェントと使う `decode` 関数を頼まれたよ。コンピューターのデータを変換するために使います。

関数にデータを渡すには **引数** を用意します。関数は、受け取ったデータを変数として使えるよ。

**`info` という引数を1つ持つ `decode` 関数を作ろう。**

```python
def decode(info):
    pass
```

## ステップ2
`info` で文字を受け取れるようになったね。コンピューターには、その文字に対応する数を返します。

まず `||logic:if||` を使い、`info` が `"a"` なら `1` を返そう。

if のあとに `||logic:else||` を入れ、知らない値を受け取ったら `0` を返すようにしよう。

```python
def decode(info):
    if info == "a":
        return 1
    else:
        return 0
```

## ステップ3

基本の関数ができたね。ほかの文字にも対応できるようにしよう。

作った if に `||logic:elif||` を加えます。

次の表を見て、正しい数を返す条件を作ろう。

| info に来る文字 | return で返す数 |
|----------|--------|
| `a`      | `1`    |
| `b`      | `2`    |
| `c`      | `3`    |
| `d`      | `4`    |
| それ以外 | `0` |

```python
def decode(info):
    if info == "a":
        return 1
    elif info == "b":
        return 2
    # このあとも同じように続ける
    else:
        return 0
```

## コードを動かそう！

準備ができたら実行して、うまく動くか見てみよう！

*実行する前に、エージェントの上にある **ビット入力をリセット** ボタンを押してね。*

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
