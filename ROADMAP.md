# ROADMAP.md — sqrtile-pnet（平方分割×p-net探索）

このロードマップは「固定分数 \(p/q\) を実現する p-net/c-net を探索し、正方形サイズと最終的に配置（座標）まで復元する」ための **章立て（Chapter 0〜10）** と、各章の **受け入れ基準（Acceptance）** を定義します。

- 章を跨ぐ前に **必ず Acceptance を満たす**（Gate方式）
- 実装作業は Codex 等に委譲し、人間は **数式・アルゴリズム仕様の決定**と **最終確認**に集中する
- すべての仕様は `config/target_ratio.json` を基準にする（コードへのベタ書き禁止）

---

## 前提（開発環境）

- Windows + VS Code
- Dev Container（Docker Desktop）で Linux 環境を標準化
- 依存：GMP / FLINT / NTL / Python / pytest（第0章で導入済みの想定）

---

## 共通ルール（抜粋）

- **推論は人間**、実装は Codex（詳細は `AGENTS.md`）
- **TDDライク**：まず小さな単体テスト → 実装 → 統合テスト
- **厳密**：mod ふるい → big-int 確定 → 有理/整数復元
- **多重辺を将来許す**：内部表現は「辺ID」を必須（単純グラフ生成でも内部表現は multigraph-ready）

---

## 共通コマンド（Dev Container 内）

### ビルド＆CTest
```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

### Python統合テスト（導入後）
```bash
python3 -m pytest -q
```

---

# Chapter 0 — リポジトリ骨格（完了想定）

> 第0章は既に実施済みの想定。未完ならここを先に完了させる。

## Deliverables
- Dev Container 起動可能
- `scripts/bootstrap.sh` が動く
- `ctest` がパスする

## Acceptance
- `ctest --test-dir build` が成功する
- `git status` が clean（未コミット変更なし）

---

# Chapter 1 — 仕様固定（Spec）とロードマップ整備

## Goal
- このプロジェクトで「何を正として実装するか」を文章で固定する
- 以降 Codex が迷わず実装できるように、入力/出力/検証項目を確定する

## Deliverables
- `ROADMAP.md`（このファイル）
- `SPEC.md`（数式仕様・I/O仕様・不変条件の定義。**短くても良いが曖昧にしない**）
- `docs/ENV.md`（コンテナ内依存のバージョン出力メモ：任意）

## SPEC.md に最低限書くこと（章の受け入れ条件として固定）
- p-net / c-net の定義（このプロジェクト内での用語）
- 入力：`p,q,N_max` と探索対象（単純グラフから開始）
- 判定式：`(p+q)*t_e == p*T`（`T=tau(G)`, `t_e=tau(G/e)`）
- 出力ファイル形式（候補グラフの保存形式、候補辺の指定方法）
- “正しさ検証” の項目一覧（比一致、面積一致、重なりなし等）

## Acceptance
- `SPEC.md` を読めば「次章の実装方針」が一意に決まる
- `ctest` がパスする
- `git status` clean

---

# Chapter 2 — グラフコア（辺ID・埋め込み保持）と plantri I/O

## Goal
- plantri 出力（埋め込み付き）を壊さず保持できる `Graph` を作る
- 将来の多重辺に備えた内部表現（edge id）を確立する

## Deliverables
- `src/graph/` に以下を実装
  - `Graph`（頂点数、辺ID、端点、隣接の巡回順（rotation system））
  - パーサ：plantri **ASCII code**（`-a`）を読み込んで `Graph` 化（まずこれで十分）
  - デバッガ出力：辺リスト＋各頂点の巡回順を JSON/テキストで出力
- `apps/graph_dump`（入力→パース→ダンプ）
- テスト：plantri guide の ASCII例を fixture にしてパースできる（小例でOK）

## Acceptance
- `apps/graph_dump` が動き、同じ入力で決定的に同じ出力
- 単体テスト（CTest）でパーサが通る
- 以降の章で必要な情報（埋め込み）が `Graph` から取り出せる

---

# Chapter 3 — Laplacian 生成と `tau(G)`（スパニング木数）の mod 計算

## Goal
- Kirchhoff（行列木定理）で `tau(G)` を mod 素数で高速に計算できるようにする
- 小グラフで既知の `tau` と一致することを確認する

## Deliverables
- `src/algebra/`
  - Laplacian 構築（multigraph-ready：多重辺は次数・隣接に反映）
  - reduced Laplacian（1行1列削除）
  - `det_mod_prime()`（ガウス消去、素数 mod）
  - `tau_mod_prime(G, prime)`
- テスト：パス、サイクル、完全グラフ（小サイズ）の `tau` をチェック

## Acceptance
- `tau_mod_prime` が複数グラフで正しい
- `ctest` がパス

---

# Chapter 4 — `tau(G)` の exact 計算（big-int）

## Goal
- mod ではなく **厳密な整数**として `tau(G)` を得る（確定判定に必要）

## Deliverables
- `src/algebra/`
  - `det_exact_bigint()`（Bareiss等の fraction-free を推奨）
  - `tau_exact_bigint(G)`
- テスト：
  - 小例で `tau_exact` と `tau_mod_prime` が整合する（複数素数で照合）

## Acceptance
- 小例で exact が正しい
- `ctest` がパス

---

# Chapter 5 — 辺縮約 `G/e` と `t_e=tau(G/e)` の計算（mod ふるい）

## Goal
- 固定比判定式 `(p+q)*t_e == p*T` の **mod ふるい**を実装し、候補 (G,e) を抽出できるようにする

## Deliverables
- `src/graph/`
  - `contract_edge(G, edge_id)`（抽象グラフとしての縮約。埋め込み保持は不要でOK）
- `src/filter/`
  - `sieve_graph_mod(G, config)`：
    - `T = tau_mod_prime(G, r)` を計算
    - `t_e = tau_mod_prime(G/e, r)` を計算
    - 合同式 `(p+q)*t_e ≡ p*T (mod r)` を満たす `edge_id` が存在するか判定
- `apps/pnet_sieve`（標準入力/ファイルから複数グラフを読み、候補を出力）
- テスト：小例で候補が出る／出ないを作って確認（人工でOK）

## Acceptance
- `apps/pnet_sieve` が動き、mod ふるいが再現性を持つ
- `ctest` がパス

---

# Chapter 6 — exact 確定判定（big-int）＋候補保存形式の確定

## Goal
- mod ふるいの偽陽性を除去し、**真の一致**だけを残す
- 後段（flow/座標復元）へ受け渡せる保存形式を確定する

## Deliverables
- `src/filter/`
  - `confirm_exact(G, edge_id, p, q)`：
    - `T = tau_exact_bigint(G)`
    - `t_e = tau_exact_bigint(G/e)`
    - `(p+q)*t_e == p*T` を厳密判定
- `apps/pnet_confirm`（第5章の候補入力→確定出力）
- 出力形式（例）：
  - `out/candidates.jsonl`：`{graph_id, edge_id, planar_ascii_or_code, ...}`

## Acceptance
- exact 判定で偽陽性が落ちることを確認（テストでOK）
- 以降の章で「同じ G と edge_id」が再現できる（保存形式が確定）
- `ctest` がパス

---

# Chapter 7 — p-net の full flow（電位・電流）から正方形サイズを出す

## Goal
- `G0 = G - e` を p-net とみなし、電位差・辺電流を解いて **正方形サイズ（整数）**を得る

## Deliverables
- `src/flow/`
  - `solve_potentials_rational(G0, s, t)`（有理 or 整数化した full flow）
  - `edge_currents()`（各辺の電流）
  - `scale_to_integers()`（最小倍率で整数化し gcd 正規化）
  - compound 許容：
    - 0電流辺の扱い（縮約や除去で簡約化）
- `apps/pnet_flow`（確定候補→サイズ一覧を出力）
- テスト：小例で「サイズが正」「比が一致」を確認

## Acceptance
- 出力サイズがすべて正（=|電流|>0）
- 比 `p/q` がクロス積で一致
- `ctest` がパス

---

# Chapter 8 — dual 構築と座標復元（x/y）＋幾何検証

## Goal
- 埋め込み（rotation system）から face を列挙し dual を構成
- primal/dual の電位から **(x,y,size)** を復元し、敷き詰めを検証

## Deliverables
- `src/embed/`
  - face列挙
  - dual 構築（辺対応の写像を保持）
  - 座標復元（水平レベル＝primal電位、垂直レベル＝dual電位）
  - 幾何検証（重なりなし、面積一致、境界一致）
- `src/export/`
  - JSON（正方形ごとの x,y,size）
  - SVG（可視化）
- `apps/pnet_render`（候補→SVG/JSON）

## Acceptance
- 幾何検証がパスする（自動）
- SVG を目視して“長方形が正方形で埋まっている”と確認できる
- `ctest` と `pytest` がパス（pytestはここで導入しても良い）

---

# Chapter 9 — plantri 統合（大量探索の運用）＋並列化

## Goal
- plantri 生成とふるいを統合し、探索を現実的な時間で回す
- 16 core を活かした並列運用（res/mod 分割）を確立する

## Deliverables
- `scripts/run_plantri.sh`
  - plantri を `res/mod` で分割して並列実行
  - 出力を `out/` に分割保存
- （可能なら）plantri plugin による生成中フィルタ（後回しでもOK）
- ベンチ：グラフ/秒、通過率、ボトルネックのログ

## Acceptance
- `res/mod` 分割で複数プロセスが安定動作
- 数時間級の実行で結果が出る（少なくとも候補が出る/出ないが確定する）
- ログで「どこが遅いか」が追える

---

# Chapter 10 — 高速化・多重辺対応・探索空間の拡張

## Goal
- 必要に応じて探索空間を拡張しつつ（多重辺、2-connected など）、性能を上げる
- ここは実測ベースで、効果があるものだけ実装する

## Deliverables（候補）
- 多重辺を含む埋め込み形式の入力対応（plantri edge code など）
- 局所フィルタ（候補辺が短い別経路を持つ等）で早期枝刈り
- `tau(G/e)` を辺ごとに毎回計算しない高速化（線形方程式/transfer-current 方向）
- FLINT/NTL の活用（mod 行列式の高速化、CRT 等）

## Acceptance
- Chapter 9 の探索が明確に速くなる（実測で確認）
- 多重辺を含む例で pipeline が壊れない
- テストが整備され、再現性が保たれる

---

## 付録：章を進める時のGit運用（推奨）

各章ごとにブランチを切ってマージする（初心者でも安全）：
```bash
git switch -c ch01-roadmap
# 作業
git add -A
git commit -m "docs: add roadmap and spec skeleton"
git switch main
git merge --no-ff ch01-roadmap
```
