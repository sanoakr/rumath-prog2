# プログラミング及び実習2 2026

**後期 木曜 4・5 限 ＠ 1-609**（担当: 佐野 彰）

[:fontawesome-brands-microsoft: Teams 科目チームを開く](https://teams.microsoft.com/l/team/19%3AJgKcvpwTAspf08eCgp-kWfWqqOLFiWKFZU68r7_L_co1%40thread.tacv2/conversations?groupId=9c9eabd5-f677-4a95-8372-3e46f2e0a0c9&tenantId=23b65fdf-a4e3-4a19-b03d-12b1d57ad76e){ .md-button .md-button--primary }
[:material-gavel: aiJudge（オンラインジャッジ）を開く](https://judge.math.ryukoku.ac.jp/){ .md-button }

この科目では、前期の「プログラミング及び実習1」に続いて、各 OS 標準の C 言語開発環境（WSL / macOS）を自分の PC 上に構築し、
関数・配列・スコープ・再帰などの C 言語の基本を演習で身につけます。

!!! info "この科目での質問方法"
    質問は Teams の科目チームの **「★ 質問用チャネル」** に投稿してください。
    詳しくは [この科目での質問方法](how-to-ask.md) を読んでください。

## 講義内容と演習課題

スライドと演習ページは講義の進行に合わせて順次公開します。

<div class="schedule" markdown>

| 回 | 日付 | スライド | 演習ページ | 内容（予定） |
|:--:|:--:|:--:|:--:|---|
| ex00 | 09/24 | [prog2-00.pdf](slides/prog2-00.pdf) | — | ガイダンス（科目の概要・進め方） |
| ex01 | 09/24 | [prog2-01.pdf](slides/prog2-01.pdf) | [ex01](ex01.md) | イントロ、C プログラミング環境の構築、シェルコマンドの操作 |
| ex02 | 10/01 | [prog2-02.pdf](slides/prog2-02.pdf) | [ex02](ex02.md) | C プログラムのコンパイル、C プログラミングの復習 |
| ex03 | 10/08 | [prog2-03.pdf](slides/prog2-03.pdf) | [ex03](ex03.md) | C 言語の関数（main() 関数と return 文）、変数型 |
| ex04 | 10/15 | [prog2-04.pdf](slides/prog2-04.pdf) | [ex04](ex04.md) | 文字型、書式付き入出力、繰り返し処理、define マクロ定義、標準ライブラリ |
| ex05 | 10/22 | [prog2-05.pdf](slides/prog2-05.pdf) | [ex05](ex05.md) | 配列変数 |
| ex06 | 10/29 | [prog2-06.pdf](slides/prog2-06.pdf) | [ex06](ex06.md) | 二重の繰り返し、配列変数の応用（統計量、ソート、数え上げ） |
| ex07 | 11/05 | [prog2-07.pdf](slides/prog2-07.pdf) | [ex07](ex07.md) | 前半のまとめ（模擬試験的演習課題） |
| exam08 | 11/12 | [prog2-08.pdf](slides/prog2-08.pdf) | [exam08](exam08.md) | プログラミング試験（小テスト） |
| ex09 | 11/19 | [prog2-09.pdf](slides/prog2-09.pdf) | [ex09](ex09.md) | C 言語の関数定義、関数のプロトタイプ宣言 |
| ex10 | 11/26 | [prog2-10.pdf](slides/prog2-10.pdf) | [ex10](ex10.md) | 引数のある関数定義、配列を引数とする関数 |
| ex11 | 12/03 | [prog2-11.pdf](slides/prog2-11.pdf) | [ex11](ex11.md) | 変数のスコープ |
| ex12 | 12/10 | [prog2-12.pdf](slides/prog2-12.pdf) | [ex12](ex12.md) | 多次元配列 |
| ex13 | 12/17 | [prog2-13.pdf](slides/prog2-13.pdf) | [ex13](ex13.md) | 関数の応用・再帰 |
| ex14 | 12/24 | [prog2-14.pdf](slides/prog2-14.pdf) | [ex14](ex14.md) | 後半のまとめ |
| exam15 | 01/07 | [prog2-15.pdf](slides/prog2-15.pdf) | 準備中 | プログラミング試験（小テスト） |

</div>

## 関連情報

### 環境構築

- [Windows への WSL の導入と日本語化](setup/wsl-install.md)
- [Ubuntu Linux の C 言語開発環境](setup/ubuntu-c.md)
- [macOS の C 言語開発環境](setup/macos-c.md)
- Visual Studio Code のインストール（中野）: [Windows](http://www602.math.ryukoku.ac.jp/Prog1/vscode-win.html) / [macOS](http://www602.math.ryukoku.ac.jp/Prog1/vscode-mac.html)
- [WSL のための Visual Studio Code 設定](setup/vscode-wsl.md)
- [WSL と Windows とのファイル共有](setup/wsl-file-sharing.md)
- [Visual Studio Code と（日本語）文字コード](setup/vscode-encoding.md)
- [簡単な C プログラムをコンパイル・実行してみる](setup/c-hello.md)

### ツール・サービス

- [aiJudge（オンラインジャッジ）](https://judge.math.ryukoku.ac.jp/) — 演習課題の提出・自動採点
    （[使い方ガイド](https://sanoakr.github.io/aijudge/student/)）
- [PC 画面のスクリーンショットを撮る](setup/screenshot.md)
- [paiza ラーニングでクーポンコードを使う](setup/paiza-coupon.md)
- [GitHub Copilot の有効化・無効化](setup/github-copilot.md)
- [WebTerm Learn でターミナル操作を練習する](setup/webterm.md)
