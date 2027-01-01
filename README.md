# AI駆動開発ポートフォリオ（zqsbdks）

> **設計する。指揮する。実機で検証する。**  
> AIエージェント（Claude Code / Codex / Google Antigravity 等）との協働により、Webフルスタック店舗DXシステム・依存ゼロWebGL2創作OS・Godot 4 HD-2Dゲームまで一貫設計・実装・自動テスト・クラウド公開を行っています。

---

## 🌐 ブラウザで今すぐ体験できる公開デモ（Google Cloud Run・秒速起動）

| アプリ | オンライン体験URL（Google Cloud Run） | ログイン・操作メモ |
| :--- | :--- | :--- |
| **01 MarketFlow**（多店舗スーパーDXシステム） | **[▶ ブラウザで開く（MarketFlow）](https://marketflow-portfolio.cloud.run)** | ログイン画面の **ワンクリック体験ボタン**（店長 `E00001`・高円寺店 ／ 本部 `E00010`・全30店舗閲覧）から即ログイン可 |
| **02 NovelStudio-Showcase**（WebGL2 創作OS＆対話型RPG） | **[▶ ブラウザで開く（NovelStudio OS）](https://novelstudio-showcase.cloud.run)** | ログイン不要・APIキー不要の **組込みSSEデモ** ですぐに続写・防失憶管理・対話型RPG・日↔中切替を体験可 |

---

## ▶ 実機デモ動画（2分40秒・音声なし／字幕のみで視聴可）

<p align="center">
  <a href="https://youtu.be/BKFZxq0grSA">
    <img src="./assets/video_banner.png" alt="AI駆動開発ポートフォリオ 実機デモ動画（2分40秒）" width="840" />
  </a>
</p>

<p align="center">
  <b><a href="https://youtu.be/BKFZxq0grSA">▶ YouTubeで実機デモ動画を見る（https://youtu.be/BKFZxq0grSA）</a></b>
</p>

**チャプター直接ジャンプ：**  
[0:00 オープニング](https://youtu.be/BKFZxq0grSA?t=0) ｜ [0:09 01 MarketFlow（自動発注・自動値引・AI助手）](https://youtu.be/BKFZxq0grSA?t=9) ｜ [0:48 02 NovelStudio OS（WebGL2・挿絵＆動画化・RPG）](https://youtu.be/BKFZxq0grSA?t=48) ｜ [1:29 03 流蛍村物語 HD-2D（実機農場・6季天候）](https://youtu.be/BKFZxq0grSA?t=89) ｜ [2:01 AIエージェント運用実践（Rules・Hooks・21+ Skills・QA）](https://youtu.be/BKFZxq0grSA?t=121) ｜ [2:32 リンク一覧](https://youtu.be/BKFZxq0grSA?t=152)

---

## 📦 代表プロダクト 3作品

| # | プロジェクト | オンライン体験 | 技術スタック | 主な機能・品質検証ハイライト |
| :-: | :--- | :-: | :--- | :--- |
| **01** | [**MarketFlow-Portfolio**](https://github.com/zqsbdks/MarketFlow-Portfolio) | [**🌐 Cloud Run**](https://marketflow-portfolio.cloud.run) | FastAPI · MySQL / SQLite · Redis · Vue 3 · TypeScript · ECharts · Docker · Cloud Run | **多店舗スーパー運営DXシステム**。30店舗×60日データ、本部/店舗権限分離＆3言語UI、**7日間需要予測による自動発注**＆12:00 JST締切ロック、**時間帯・賞味期限連動の自動値引ルール**、**承認カード付きAI経営アシスタント**（Fernet暗号化キー管理）。`pytest 326` / `mypy 168 files 0 err` / `vitest 37/37` |
| **02** | [**NovelStudio-Showcase**](https://github.com/zqsbdks/NovelStudio-Showcase) | [**🌐 Cloud Run**](https://novelstudio-showcase.cloud.run) | 純 Node.js 22（外部npm依存ゼロ） · WebGL2 GLSL · SSE · Docker · Cloud Run | **WebGL2 液態ガラス マルチモーダルAI創作OS**。3D Bento司令塔＆⌘Kパレット、日↔中ライブ切替、防失憶コンテキスト注入＆SSEリアルタイム続写、**小説→ワンクリック挿絵生成（鎖顔）＆音画同期アニメ動画化パイプライン**、対話型RPG、**Cloud Showcase SSRF防御**・原子的保存（`tmp+rename`） |
| **03** | **流蛍村物語 HD-2D**（開発中・非公開） | [▶ 実機動画](https://youtu.be/BKFZxq0grSA?t=89) | Godot 4.7.2 Forward+ · GDScript · 自研空間・水面・積雪シェーダー | **3D空間×ドット絵 HD-2D スローライフゲーム**。単一グローバルシェーダーパラメータで春桜・夏晴・夏雨（濡れ石畳＆雨幕）・秋夕焼けゴッドレイ・冬積雪＆つらら・夏夜源氏蛍をリアルタイム連動。現在制作中の開場農場シーンを動画内にて1080p実機プレイ公開 |

---

## 🛠️ AIエージェント運用実践（再現性・品質・セキュリティ）

1. **永久ルール（`AGENTS.md`）× 自動ガードフック（`PreToolUse Hooks`）**  
   未承認の `git push`・本番データ触碰・誤ディレクトリ書込・破壊的削除を実行前フック（`hooks.json`）でOS層から自動遮断し、セッションを跨いでも安全レッドラインを厳守。
2. **再利用スキルパック資産化（21+ `SKILL.md`）**  
   成功した開発手順（Godotシェーダー・実機QAループ・ブラウザ自動化・GitHub/Sheets運用）を独立スキルとして整備し、タスクに応じて自動ロード。
3. **マルチエージェント並列分業オーケストレーション**  
   人間ディレクターが仕様・ファイル境界・最終体験を決定し、`調査(Read-only)` / `バックエンド` / `フロントエンド` / `独立冷酷QA` のサブエージェントをコンフリクトゼロで並列稼働。
4. **自動テスト × 実機視覚QA の二重品質ゲート**  
   静的型解析・自動テスト（`pytest` / `mypy` / `vitest`）と、実機ウィンドウ描画の目視検品・SSRF/機密スキャン（0件）を徹底し、「AIの動いたつもり」を排除。