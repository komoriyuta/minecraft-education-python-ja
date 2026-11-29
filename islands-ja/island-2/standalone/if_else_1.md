### @preferredEditor python
### @flyoutOnly true
### @diffs true
### @hideDone true
### @codeStart players set @s codeExecution 1
### @codeStop players set @s codeExecution 0

# if と else

```customts
namespace gameplay {
    /**
    * 天気をランダムに変えます。
    */
    //% block="天気をランダムに変える"
    export function randomWeather(): void {
        if (randint(0, 1) == 0) {
            gameplay.setWeather(CLEAR)
        } else {
            gameplay.setWeather(THUNDER)
        }
    }
}

namespace player {
    /**
    * この課題を完了します。
    */
    //% block="課題を完了する"
    export function complete(): void {
        blocks.place(Block.DiamondBlock, world(112, 150, 194))
        player.say("課題クリア！")
    }
}
```

```template
gameplay.randomWeather();

if (THUNDER) {
    player.say("");
}
```

## Pythonで場合分けしよう @showdialog

プログラムでは、条件によって処理を変えることがよくあります。条件が `||logic:True||` のときに実行したい処理を、`||logic:if||` で決められるよ。

たとえば、レインコートを着るかどうか考えてみよう。

雨が降っている → レインコートを着よう！

Pythonでは、次のように書けます。

```python
if gameplay.weather_query() == RAIN:
    player.say("レインコートを着よう！")
```

## if を使おう

`||gameplay:gameplay.weather_query()||` が `||THUNDER||`（雷雨）か調べるコードを完成させよう。雷雨のときに表示する文章を、2行目の `||player:player.say||` に入れてね。

```python
if gameplay.weather_query() == THUNDER:
    player.say("雷雨だよ！")
```

## 雨が降っていないときは？ @showdialog

条件に合うときの処理ができたね。合わないときは、どうしたらよいかな？

雨が降っていなかったら？

そのようなときは `||logic:else||` を使います。if の条件に合わなかったときの処理を書けるよ。

例を見てみよう。

```python
if gameplay.weather_query() == RAIN:
    say("Put on a coat!")
else:
    say("Just put on a jumper")
```

## else を使おう

`||THUNDER||`（雷雨）ではないときに、別の文章を表示するように完成させよう。

```python
if gameplay.weather_query() == THUNDER:
    player.say("雷雨だよ！")
else:
    player.say("雷は鳴っていないね")
```

## インデント

インデントは、行のはじめに入れる空白のことです。Pythonでは、どの処理のまとまりに入るかを、この空白で表します。

**`||player:player.complete||` を実行して課題を終えよう。必ず実行されるように、この行はインデントせず左端から書いてね。**

```python
if gameplay.weather_query() == THUNDER:
    player.say("雷雨だよ！")
else:
    player.say("雷は鳴っていないね")
player.complete()
```

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
