# ShinteLab

将棋（Shogi）まわりの道具を Go で作っています。

盤面の表現・指し手の生成・棋譜の形式・USI プロトコルといった「将棋の仕様」を
[`core`](https://github.com/ShinteLab/core) に一本化し、
エンジン・画像認識・棋譜管理はそこを参照する構成にしています。

## リポジトリ

| リポジトリ | 内容 |
|---|---|
| [**core**](https://github.com/ShinteLab/core) | 共通基盤。SFEN / USI / KIF の仕様、駒フォント生成、共有フロント `@shinte/web`（`<shogi-board>`） |
| [**engine**](https://github.com/ShinteLab/engine) | PureGo の将棋エンジン。bitboard・合法手生成（perft 検証済み）・αβ 探索・USI |
| [**prokishi**](https://github.com/ShinteLab/prokishi) | USI をクライアント／サーバに分離する gRPC プロキシ。重い思考をリモートで走らせる |
| [**suteme**](https://github.com/ShinteLab/suteme) | 盤面画像から SFEN を起こす画像認識 |
| [**kicho**](https://github.com/ShinteLab/kicho) | 棋帳。棋譜の取得・保存・外部ツールへの HTTP 配信（Wails3 デスクトップアプリ） |
| [**ikkyoku**](https://github.com/ShinteLab/ikkyoku) | 一局。中継を観ながら、盤面をその場で解析して遊ぶ（Wails3 デスクトップアプリ） |

各リポジトリは独立した Go モジュール `github.com/ShinteLab/<名前>` です。
6 つを並べて開発するためのワークスペースは [**shinte**](https://github.com/ShinteLab/shinte) にあります。

## 方針

- **Pure Go**。cgo を要求しない（SQLite も `modernc.org/sqlite`）
- **仕様は core に集約**。同じ変換を各所で書き直さない
- ドキュメント・コメントは日本語
