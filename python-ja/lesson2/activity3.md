### @explicitHints true
### @hideIteration true
# 課題3：階段を作ろう

```python
blocks.place(GRASS_BLOCK, pos(0, 0, 0))
blocks.block_with_data(GRASS_BLOCK, 0)
```

## 手順1

レンガの階段を作りましょう。`blocks.place()` を3つ使い、置く位置の **2番目（y：高さ）** と **3番目（z：南北）** を変えます。`blocks.block_with_data()` のデータ値も変えて、階段の向きを合わせましょう。

### ~ tutorialhint

壁の表示で、東・西・南・北を確かめましょう。階段の向きを表すデータ値は、**0＝西、1＝東、2＝北、3＝南** です。


[命令やブロックの使い方を日本語で見る](https://github.com/komoriyuta/minecraft-education-python-ja/blob/main/HELP.md)

```package
minecraft-python-ja=github:komoriyuta/minecraft-education-python-ja#v1.0.3
```
