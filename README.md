# AI駆動開発ポートフォリオ（zqsbdks）

> **設計する。指揮する。実機で検証する。**  
> AIエージェント（Claude Code / Codex 等）との協働により、Webフルスタック業務システム・純Node.js創作ツール・Godot 2.5D立体絵本ゲームまで一貫設計・実装・自動テスト検証を行っています。

---

## 🌐 ブラウザで今すぐ体験できる公開デモ（インストール不要・無料公開）

> ※ 無料クラウド環境（Render Free）のため、15分以上アクセスがない後の初回アクセスのみ起動に約30秒かかります。

| アプリ | オンライン体験URL | ログイン・操作メモ |
| :--- | :--- | :--- |
| **01 MarketFlow**（マルチ店舗スーパー運営システム） | **[▶ ブラウザで開く（MarketFlow）](https://marketflow-portfolio.onrender.com)** | ログイン画面の **ワンクリック体験ボタン**（店長 `E00001`・高円寺店 ／ 本部 `E00010`・全30店舗閲覧）から即ログイン可 |
| **02 NovelStudio**（長編創作＆対話型RPGワークベンチ） | **[▶ ブラウザで開く（NovelStudio）](https://novelstudio-portfolio.onrender.com)** | ログイン不要・APIキー不要の **組込みデモモード** ですぐに続写・6層メモリ可視化・対話型RPGを体験可 |

---

## ▶ 実機デモ動画（2分15秒・音声なし／字幕のみで視聴可）

<p align="center">
  <a href="https://youtu.be/8keDvTLx0nI">
    <img src="./assets/video_banner.png" alt="AI駆動開発ポートフォリオ 実機デモ動画（2分15秒）" width="840" />
  </a>
</p>

<p align="center">
  <b><a href="https://youtu.be/8keDvTLx0nI">▶ YouTubeで実機デモ動画を見る（https://youtu.be/8keDvTLx0nI）</a></b>
</p>

**チャプター直接ジャンプ：**  
[0:00 AI開発工房 起動](https://youtu.be/8keDvTLx0nI?t=0) ｜ [0:08 01 MarketFlow](https://youtu.be/8keDvTLx0nI?t=8) ｜ [0:39 02 NovelStudio](https://youtu.be/8keDvTLx0nI?t=39) ｜ [1:04 03-04 流蛍村物語 2.5D](https://youtu.be/8keDvTLx0nI?t=64) ｜ [1:42 05 AIエージェント運用実践](https://youtu.be/8keDvTLx0nI?t=102) ｜ [2:06 公開リポジトリ一覧](https://youtu.be/8keDvTLx0nI?t=126)

---

## 📦 公開ポートフォリオ 4作品

| # | リポジトリ | オンライン体験 | 技術スタック | 主な機能・品質検証ハイライト |
| :-: | :--- | :-: | :--- | :--- |
| **01** | [**MarketFlow-Portfolio**](https://github.com/zqsbdks/MarketFlow-Portfolio) | [**🌐 開く**](https://marketflow-portfolio.onrender.com) | FastAPI · MySQL 8.4 · Redis · Vue 3 · TypeScript · ECharts · Docker | **マルチ店舗運営フルスタックシステム**。30店舗模擬データ、本部/店舗権限分離＆日英中3言語UI、7日自動発注＆12:00 JST締切ロック、ロット期限追跡、DB行ロック＋楽観ロック(409)＋冪等ID、承認カード付きAI業務アシスタント。`pytest 326` / `mypy 168 files 0 err` / `vitest 37/37` |
| **02** | [**NovelStudio-Portfolio**](https://github.com/zqsbdks/NovelStudio-Portfolio) | [**🌐 開く**](https://novelstudio-portfolio.onrender.com) | 純 Node.js（外部npm依存ゼロ） · Vanilla HTML/CSS/JS · SSE | **長編小説創作＆対話型RPGワークベンチ**。6層優先度「階層型メモリ予算エンジン」、原子的保存（`tmp+rename`）＋本単位ロック＋Zip-Slip防御ZIPバックアップ、依存ゼロSVG QRスマホ閲覧、キーワード発火「世界書」付き対話型RPG GM＆APIキー不要デモ完備。Playwright E2E `0 Errors` |
| **03** | [**chongjingwuyu-Portfolio**](https://github.com/zqsbdks/chongjingwuyu-Portfolio) | [▶ 動画](https://youtu.be/8keDvTLx0nI?t=64) | Godot 4.7.2 Forward+ · GDScript · 自研 `.gdshader` | **『流蛍村物語 2.5D』立体絵本スローライフ**。自研300–400gsm厚紙シェーダー＆9-tap柔影、単一`SubViewport`で17シーン×四季×4時間帯切替、農業/料理/工房(64+画面)・56名村民AI＆2,029通の手紙・170種350gsm紙芸昆虫＆物理紙偶オート斗虫。**523 自動テスト**・**9,173ファイル静的検査 0エラー/0警告** |
| **04** | [**firefly-village-tales-Portfolio**](https://github.com/zqsbdks/firefly-village-tales-Portfolio) | [▶ 動画](https://youtu.be/8keDvTLx0nI?t=64) | Godot 4.6.3 · GDScript · JSON単一ルール表 | **『流蛍村物語』第1世代プロジェクト**。`core / runtime / ui` 3層分離アーキテクチャと55/55ツール整合自動テストを確立し、2.5D版への全面刷新の基盤を構築 |

---

## 🛠️ AIエージェント運用設計（再現性・品質・セキュリティ）

1. **役割分担＆排他タスク配分**  
   - **人間（ディレクター）**：要件定義・設計判断・ファイル境界の決定・実機手触りの最終承認  
   - **Researcher（読取専用）**：事例調査・既存コード解析・変更影響範囲の事前リスト化  
   - **Builder（排他編集）**：規約・スキル準拠で小単位実装と自動テストを実行  
   - **Cold Reviewer（別コンテキスト）**：実装時の思い込みを排除し、バグ・設計逸脱・機密漏れを独立監査
2. **4要素構造化プロンプト設計**  
   曖昧な丸投げを避け、`① 背景・目的` / `② 変更範囲（境界）` / `③ 禁止事項` / `④ 完了条件（テスト・スクショ証拠）` を明示して一発精度と再現性を最大化。
3. **永久ルール＆カスタムスキルの資産化**  
   `AGENTS.md` / `COMMANDS.md` / `NAMING.md` / `.agent/skills/`（21スキル） / 自動安全ガード `hooks` をリポジトリに常設し、同じミスを二度繰り返さない仕組みを構築。
4. **双軌品質検証＆情報セキュリティ**  
   自動テストCI × 実機目視QA（Forward+開窓実写・輝度プローブ `P5 ≥ 0.04`）を両立し、機密情報スキャン（APIキー / `.env` / 個人情報 0件）と原本リポジトリのPRIVATE分離保護を徹底。
