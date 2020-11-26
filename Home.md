# About this wiki

このwikiは2020年に開催されたLiterature Review Workshopで扱った論文のサマリーシートをまとめたものです。
11/27までに共有された資料は随時このwikiに反映していきます。

## 各ページの執筆者の一覧

- Hiroki Kato
- Reio Tanji
- Takuma Sugiyama

# How to write wiki

## 本文

```
これは本文。これは**太字**。これは*syatai*。
```

アウトプット：

これは本文。これは**太字**。これは*syatai*。

## 見出し

```
# 見出し1
## 見出し2
### 見出し3
#### 見出し4
```

アウトプット：

# 見出し1
## 見出し2
### 見出し3
#### 見出し4

## 箇条書き

```
- 箇条書き1
    - 入れ子にするには**半角4文字**空ける

1. 数字付き箇条書き
1. 数字付き箇条書き
    1. 入れ子箇条書き
    1. 入れ子箇条書き
1. 数字付き箇条書き
    - こんなこともできます
    - やったね
```

アウトプット：

- 箇条書き1
    - 入れ子にするには**半角4文字**空ける

1. 数字付き箇条書き
1. 数字付き箇条書き
    1. 入れ子箇条書き
    1. 入れ子箇条書き
1. 数字付き箇条書き
    - こんなこともできます
    - やったね

## 引用

```
本文です。
> 引用です。
引用です。

1行空けて本文に戻ります。
```

アウトプット：

本文です。
> 引用です。
引用です。

1行空けて本文に戻ります。

## 水平線

```
水平線の前

----
水平線の後
```

アウトプット：

水平線の前

----
水平線の後

## URLと画像の挿入

```
URL挿入は[こんな感じ](http://hoge.com)

画像挿入は

![こんな感じ](https://hr-tech-lab.lapras.com/wp-content/uploads/github_top.png)
```

アウトプット：

URL挿入は[こんな感じ](http://hoge.com)

画像挿入は

![こんな感じ](https://hr-tech-lab.lapras.com/wp-content/uploads/github_top.png)

## 数式挿入

**Google Chrome推奨**
Chromeの拡張機能である [MathJax Plugin for Github](https://chrome.google.com/webstore/detail/mathjax-plugin-for-github/ioemnmodlmafdkllaclgeombjnmnbima)をダウンロードする。以上です。

```
インラインの数式は $y = x$。こんな感じで出てくるよ。

数式のブロック表示はこんな感じだよ

$$y = x$$

`align`を用いた複数の数式をイコールでつなげることもできるよ

$$
\begin{align}
  y &= (x + z)^2 \\\\
    &= x^2 + 2xz + z^2
\end{align}
$$
```

アウトプット：

インラインの数式は $y = x$。こんな感じで出てくるよ
数式のブロック表示はこんな感じだよ

$$y = x$$

`align`を用いた複数の数式をイコールでつなげることもできるよ

$$
\begin{align}
  y &= (x + z)^2 \\\\
    &= x^2 + 2xz + z^2
\end{align}
$$