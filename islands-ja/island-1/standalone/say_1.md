### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStop players set @s f1-say-complete 1


# 島1 ― メッセージを表示しよう
```template
player.say("こんにちは、世界！")
```

## say() を使ってみよう @showdialog

Pythonの `||player:say()||` を使ってみよう。この命令は、自分からのメッセージをチャットに表示するよ。

たとえば、次のように書くと、

`||player:player.say("Hello world!")||`

次のように表示されます。
> チャットに「こんにちは、世界！」と表示されます。

## 自分でも試そう
実行ボタンを押して、下のプログラムを動かしてみよう。
ほかにどんなことを伝えたいかな？ `" "` の中のオレンジ色の文字を書きかえて、試してみよう。
```python
player.say("こんにちは！")
```

## 引用符は何のため？ @showdialog
say の中の文章は、引用符 `" "` で囲んでいるね。

どうして必要なのかな？

Pythonでは、文字として扱うデータを引用符で囲みます。このような文字のまとまりを「文字列」と呼ぶよ。


## ほかにはどんなデータがある？ @showdialog

文字列は、Pythonで使えるデータの種類の1つです。ほかにも **データ型** があるよ。
- 整数：1、5、-2 など、小数点のない数。
- 浮動小数点数：1.4、5.7、-3.8 など、小数を表す数。
- 真偽値：`True`（正しい）または `False`（正しくない）。先頭のTとFは大文字で書きます。

`||player:say()||` では、これらは引用符で囲まずに表示できるよ。

## ほかのデータも表示しよう
`||player:player.say||` のかっこの中を引用符ごと消して、ほかの種類のデータを入れてみよう。

たとえば、整数の `5`、小数の `1.4`、真偽値の `True` を試せるよ。

```diffpython
player.say()
----------------------
player.say(5)
```

## 課題クリア
**Esc** キーでコードの画面を閉じて、変数のレッスンを探そう。

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
