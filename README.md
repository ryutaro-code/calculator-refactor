# calculator-refactor

ポートフォリオ研修の課題「復習-電卓作成」のリポジトリです。
中間課題で作った電卓を、クラスを使って作り直しています。

## 資料

| 資料 | 中身 |
| --- | --- |
| [仕様書](docs/仕様書.md) | 画面・入力・計算結果・エラーの決まり（講師への質問の回答を反映） |
| [状態遷移図](docs/状態遷移図.md) | 電卓の状態と、ボタンを押したときの移り変わり |

## 進め方

1. 実装は手順ごとにイシューを立てる
2. 作業用のブランチで書く
3. プルリクエストでレビューをお願いする

進み具合は [Issues](../../issues) と [Pull requests](../../pulls) で見られます。

| 手順 | 作るもの |
| --- | --- |
| 1 土台 | Operation・CalcState・Config・DivisionByZeroError |
| 2 入力の係 | InputBuffer（テストに Vitest を使う） |
| 3 計算の係 | Evaluator |
| 4 整形の係 | NumberFormatter |
| 5 まとめ役 | Calculator |
| 6 画面とつなぐ | KeyMapper・DomDisplay・HTML・CSS・main.ts |
| 7 仕上げ | クラス図の見直し・システムテスト |

## 動かし方

```bash
npm install
npm run dev
```

## 使っている技術

TypeScript、Vite、Vitest（手順2から）
