# Minecraft Education やさしい日本語教材

Python Coding Course（10レッスン）、ブロック入門（6レッスン）、ブロックで宇宙探検（6レッスン）、Python Islands（6ワールドと同梱の発展課題）で使うMakeCode教材です。説明、ヒント、コードの案内文を、短くわかりやすい日本語にしています。

[命令とブロックの日本語ヘルプ](HELP.md)

## はじめかた

日本語版ワールドでCキーを押すと、今の課題を開けます。ワールドファイルは、このリポジトリでは配布していません。

[レッスン1の課題1を開く](https://minecraft.makecode.com/?lang=ja#tutorial:github:komoriyuta/minecraft-education-python-ja/python-ja/lesson1/activity1)

## コードの読み方

`agent.move` などの命令名は、Pythonで使う名前のままです。文字を変えると動かなくなるので、そのまま入力してください。説明とヒントで、使い方を日本語で確かめられます。

猫の名前や果物の英単語、ブロック名のリストは、ABC順の並べかえやワールド内の判定に使います。そのため、コードと問題では元のつづりを残しています。

問題には、直すための未完成のコードが含まれています。ヒントに沿って空欄や記号、字下げを直してください。

## 翻訳の範囲

- Python入門41ページ、ブロック入門21ページ、宇宙探検21ページ、Pythonの島66ページ、日本語の手引き1ページ
- 課題の説明、ヒント、コード内の案内コメント
- 授業で使う命令のブロック名、方向、引数の説明、ツールチップ
- 日本語で開く設定と、命令・ブロックの補助ヘルプ

MakeCode本体のホーム画面や、Microsoftの外部ヘルプサイトは、この教材とは別に管理されています。

## 元の教材

[Mojang/EducationContent](https://github.com/Mojang/EducationContent/tree/d6f2043b27dfd6bf4abdcc01e1c58cd280f3cf41/python) の日本語訳です。元の教材の権利は原著作者に帰属します。MicrosoftやMojangの公式翻訳ではありません。

ワールドファイル、テクスチャ、保存データは含みません。教材の場所を示す画像は、配布元の公開画像を参照しています。英語のフローチャートは、日本語の手順に置き換えています。

Pythonの島の元教材は [CausewayDigital/Minecraft-EE-MakeCode](https://github.com/CausewayDigital/Minecraft-EE-MakeCode/tree/fae34b2b4137cbfd6eb3a92da5f248e2589fc5a3/tutorials/python-islands) です。元の教材の権利は原著作者に帰属します。

[ブロック入門を開く](https://minecraft.makecode.com/?lang=ja#tutorial:github:komoriyuta/minecraft-education-python-ja/block-ja/coding-fun/lesson-1/agent-move) ／ [Pythonの島を開く](https://minecraft.makecode.com/?lang=ja#tutorial:github:komoriyuta/minecraft-education-python-ja/islands-ja/island-1/lake/lake_1)

地面の危険判定のTrue/Falseの説明、rangeの回数、関数名の表記を、教材の実装に合わせて補正しています。

## ブロックで宇宙探検（Block 2）

[最初の課題を開く](https://minecraft.makecode.com/?lang=ja#tutorial:github:komoriyuta/minecraft-education-space-ja/block-ja/coding-fun/lesson-7/material_detect)

ワールドのレッスン1〜6は、元教材の `coding-fun/lesson-7`〜`lesson-12` に対応します。まちがいを直す課題と、1回だけ試す課題は、元の判定やコードを保っています。

元教材の読み込みを妨げていた3点も修正しました。3D移動の開始コードに閉じ括弧を補い、自由制作の余分な閉じ括弧を取り除き、鉱石を調べる参考コードの定数を `IRON_ORE`・`GOLD_ORE`・`DIAMOND_ORE`・`EMERALD_ORE` にそろえています。

宇宙編のワールドは、MakeCodeの古いキャッシュを避けるため、[宇宙編専用リポジトリ](https://github.com/komoriyuta/minecraft-education-space-ja)を参照します。ここにも教材の写しを残しています。
