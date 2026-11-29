### @preferredEditor python
### @flyoutOnly true
### @diffs false
### @hideDone true
### @codeStop players set @s f1-var-complete 1


# 変数を使ってみよう


```template
// 下の文字列を書きかえて、自分のメッセージにしよう
my_variable = "Test"

// 次の行は、変数の中身をゲームのチャットに表示します
player.say(my_variable)
```


## 変数って何？
**変数** は、データを覚えておくための名前です。保存したデータを、あとで取り出して使えます。変数の名前は自分で決めるよ。

変数を作るには、次のように書きます。

`||variables:my_variable = "Hello world"||`


動かして、何が起きるか見てみよう。`" "` の中の文章も変えてみてね。


## 変数の中身を変えよう

一度作った **変数** の中身も、同じ書き方で変えられます。たとえば、

`||variables:my_variable = "Hello"||`

次の行を書くと、`"Hello"` が `"World"` に変わります。

`||variables:my_variable = "World"||`

変数を作る行と `||player:player.say(STRING)||` の間に新しい行を加え、`||my_variable||` の中身を変えてみよう。

```python

my_variable = "Hello"

// 次の行で、変数の中身を "Hello" から "World" に変えます

my_variable = "World"

```

## 変数のおさらい
変数は、いろいろなプログラムで使う、とても便利な仕組みです！

Pythonでは、文字列・整数・小数・真偽値などを入れて、プログラムのほかの場所でも使えます。

基本の書き方は「変数の名前 = 入れるデータ」です。
`||variables:variable_name = data_being_stored||`

例を見てみよう。

`||variables:name = "bob"||`

`||variables:age = 5||`


**課題クリア！**

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.1.0
```
