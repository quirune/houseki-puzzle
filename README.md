# Houseki Puzzle（宝石パズル）

**A logic puzzle with procedurally generated boards and five difficulty levels.**

[Play](https://quirune.github.io/houseki-puzzle/) · [日本語](#日本語)

## Overview

Inspired by an enthusiasm for Queens, Houseki Puzzle expands the board sizes and difficulty options of the familiar placement puzzle.

Place exactly one gem in each row, column and colored region. Gems must not touch, even diagonally.

## Motivation

After enjoying Queens, I wanted a more challenging version of this kind of logic puzzle. Houseki Puzzle was created to offer larger boards and harder deduction-based puzzles, with a generator that aims to produce boards at different difficulty levels.

## Features

- Board sizes from 6×6 to 12×12.
- Five difficulty levels.
- Tap to mark or unmark a cell; double-tap to place or remove a gem.
- Drag to mark multiple cells; optional automatic exclusion marks.
- Hints that mark an incorrect cell rather than revealing a gem.
- Three lives, timer, undo and restart.
- Local settings storage, next-board prefetching and PWA offline support.

## Implementation

The generator first constructs a valid solution and grows connected colored regions around it. It then searches for better region boundaries using hill climbing with temperature-based acceptance of some worse candidates.

A deduction solver evaluates boards using basic elimination, row/column confinement and subset deductions. The generator accepts boards solved by the deduction solver, aiming for a unique solution without guessing. Difficulty is estimated using initial placements, stalls and deduction statistics.

| Level | Target difficulty |
| --- | --- |
| Apprentice (見習い) | Confinement deductions |
| Artisan (職人) | Subsets of 2–3 |
| Master (名匠) | No initial placements; extensive subset deductions |
| Legend (伝説) | Subsets of 4 |
| Divine (神業) | Subsets of 5 |

Small boards use adjusted targets. If the search budget is exceeded, the generator can return the best solvable candidate rather than a board meeting every requested difficulty criterion. Generation is split into short asynchronous steps to reduce UI blocking.

## Development

Built with HTML, CSS and JavaScript, with a web app manifest and service worker. No build step or package installation is required. Serve the repository root over HTTP for local development; GitHub Pages hosts the static files.

## Limitations

Higher difficulty boards may take longer to generate. The exact difficulty is not guaranteed when fallback generation is used. Device-specific offline testing is not documented.

---

## 日本語

**Queensにハマったことをきっかけに制作した、高難易度の推理パズル。**

[遊ぶ](https://quirune.github.io/houseki-puzzle/)

### 開発のきっかけ

Queensにハマり、もっと難しい問題を解きたいと思ったことが制作のきっかけです。盤面サイズと難易度の幅を広げ、より高度な推理を楽しめるパズルを目指しています。

### ルール・特徴

各行・各列・各色に宝石を1つずつ配置し、宝石同士は斜めを含めて隣接させません。

- 6×6〜12×12、見習いから神業まで5段階。
- タップで✕、ダブルタップで宝石、ドラッグで連続マーキング。
- ヒント、自動✕、ライフ3つ、タイマー、やり直し、Undo。
- 設定の端末内保存、次の盤面の先読み、PWA対応。

### 生成アルゴリズム

正解配置を固定して色領域を成長させ、領域の連結性を維持しながら境界を変更します。山登り法をベースに、温度に応じて評価の低い候補も受け入れる探索を行います。

基本推論・収まり推論・部分集合推論で全ての宝石が確定する盤面を採用します。序盤の確定数、推理の停滞回数、部分集合推論の使用量などから難易度を評価します。

### 難易度と制限

見習いは収まり推論、職人は2〜3つ組の部分集合推論、名匠は序盤の確定なしで多数の部分集合推論、伝説・神業はそれぞれ4・5つ組の推論を目標とします。ただし、小さい盤面では条件が調整され、探索上限に達した場合は目標難易度を完全に満たさない解ける盤面を返す場合があります。高難易度では生成に時間がかかることがあります。

## License & Attribution

An independent fan-made project, not affiliated with Queens. No open-source license is currently specified.
