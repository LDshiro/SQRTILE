# AGENTS.md — sqrtile-pnet（平方分割×p-net探索）開発ガイド

この文書は **人間（あなた）** と **コーディング・エージェント（Codex等）** のための共同作業ガイドです。  
目的は「固定分数 \(p/q\) を実現する p-net/c-net を探索し、正方形サイズと最終的に配置（座標）まで復元する」ための **再現性・正確性・実装の進めやすさ** を最大化することです。

---

## 0. 基本方針（最重要）

- **推論は人間が担当**：エージェントには「実装」「テスト追加」「ファイル整備」を主にやらせる。  
  アルゴリズムや式の選択・変更は、必ず人間が決めてから指示する。
- **再現性優先**：開発環境は Dev Container（Docker）を標準とし、依存を固定する。
- **TDDライク**：小さい単体テスト→実装→統合テスト→速度改善 の順で進める。
- **厳密計算優先**：浮動小数点での「たぶん正しい」を避ける。  
  ふるい（mod）→確定（big-int）→復元（有理/整数）の流れを維持する。

---

## 1. 目標とスコープ

### 1.1 最終ゴール（プロジェクトの到達点）
入力：既約分数 \(p/q\)、上限タイル数（辺数） \(N\)（例：60）  
出力：  
- (A) p-net（= c-net から特定辺を除いた2極ネットワーク）の候補
- (B) 正方形サイズ一覧（整数）
- (C) 正方形配置（各正方形の (x, y, size) ）
- (D) 検証（重なりなし、面積一致、境界一致、比一致）
- (E) 可視化（SVG/JSON/Bouwkamp code 等）

### 1.2 第0〜第10章の設計思想
- 第0章：リポジトリ骨格・環境・役割分担
- 第1章：ROADMAP.md（章立て・受け入れ基準）
- 第2章以降：モジュールを積み上げて「探索→確定→復元→可視化」

---

## 2. 数学仕様（エージェントが勝手に変えないこと）

### 2.1 現在のターゲット（当面固定）
- \(p = 833719\)
- \(q = 265381\)
- \(p+q = 1,099,100 = 2^2 \cdot 5^2 \cdot 29 \cdot 379\)

この値は `config/target_ratio.json` に置き、コード中にベタ書きしない。

### 2.2 グラフと判定条件（固定比の一致）
- c-net を平面グラフ \(G\)（単純グラフから開始）とし、**特別な辺** \(e=(s,t)\) を指定する。
- p-net は \(G_0 = G - e\)（この \(s,t\) が極）。
- 無重み（全辺コンダクタンス1 / 抵抗1）とする。

固定比条件（重要）：
- \(T=\tau(G)\)：グラフ \(G\) のスパニング木総数
- \(t_e\)：辺 \(e\) を含むスパニング木数  
  実装上は **縮約**で計算する：  
  \[
    t_e = \tau(G/e)
  \]
- 目的の比 \(p/q\) を満たす必要十分条件（当面の仕様）：
  \[
    (p+q)\,t_e = p\,T
  \]
  ※ ここでの同値関係（抵抗↔確率）は別文書（SPEC/ROADMAP）で説明済みとして、エージェントは式をそのまま実装すること。

実装での注意：
- \(\gcd(p,p+q)=1\) なので **必ず \((p+q)\mid T\)** が必要条件。  
  よって `tau_mod_prime` で剰余チェック（2,5,29,379）を強いフィルタに使える。

---

## 3. 将来の多重辺対応（今から入れる設計制約）

現段階は plantri を使うため **単純グラフ**から開始するが、同サイズ正方形や compound を許すと **多重辺（parallel edges）** が自然に現れ得る。

従って、内部のグラフ表現は初手から以下を満たすこと：

- 辺は **一意なID** を持つ（端点だけで同一視しない）
- 隣接リストは「隣接頂点」ではなく **隣接する辺ID** を保持できる
- `Edge{u,v}` が複数存在し得る前提でアルゴリズムを組む
- ループ辺（u==v）は当面扱わない（plantri由来では出ない）  
  将来対応する場合は別途SPEC化する

---

## 4. 推奨リポジトリ構成（骨格）

（実際のディレクトリ構成は第0章で作成する）

- `config/`  
  - `target_ratio.json`（p, q, primes, N上限など）
- `src/`：ライブラリ実装（C/C++）
  - `graph/`（辺ID・埋め込み（rotation system）対応）
  - `algebra/`（Laplacian、行列式、mod/big-int）
  - `filter/`（固定比ふるい：mod → exact）
  - `flow/`（full flow、電位、電流、整数化）
  - `embed/`（面列挙、dual構築、配置復元）
  - `export/`（JSON/SVG/Bouwkamp等）
- `apps/`：CLI（小さく分割）
  - `pnet_sieve`（modふるい）
  - `pnet_confirm`（exact確定）
  - `pnet_flow`（サイズ算出）
  - `pnet_render`（配置・SVG）
- `tests/`
  - `c/`（単体テスト：assert/CTest）
  - `python/`（統合テスト：pytest、出力検証）
- `third_party/plantri/`：plantri本体＋plugin（取得手順は scripts に）
- `scripts/`：ビルド/実行/並列実行/集計
- `docs/`：章ごとのメモ・図

---

## 5. 開発環境（Windows + VS Code）

### 5.1 推奨：Dev Containers（Docker Desktop）
- Windows上の VS Code で `Dev Containers` 拡張を使い、コンテナ内でビルド・実行する。
- 依存（GMP/FLINT/NTL/clang/cmake/ninja/python）はコンテナにまとめる。

### 5.2 代替：WSL2 直
- Dockerが重い場合に採用。  
  ただし依存が分散しやすいので、最初は Dev Containers を推奨。

---

## 6. ビルド・テストの標準コマンド（エージェント必須）

### 6.1 C/C++（CMake+Ninja）
```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

### 6.2 Python（pytest）
```bash
python3 -m pytest -q
```

### 6.3 “提出前ルール”
- 変更を加えたら **必ず** `ctest` と `pytest` を回す（少なくとも該当サブセット）
- 出力が増える場合は `out/` に出し、`.gitignore` で除外する

---

## 7. Git運用（初心者向け：最低限）

### 7.1 最初の設定（最初に一度だけ）
```bash
git config --global user.name "YOUR_NAME"
git config --global user.email "YOUR_EMAIL"
```

### 7.2 ブランチ運用（推奨）
- `main`：常に動く状態
- 章や機能ごとにブランチを切る（例：`ch00-skeleton`, `ch02-graph-io`）

```bash
git switch -c ch00-skeleton
# 作業...
git status
git add -A
git commit -m "chore: initial repo skeleton"
git switch main
git merge --no-ff ch00-skeleton
```

### 7.3 よく使うコマンド
```bash
git status
git diff
git log --oneline --decorate --graph --all
git restore <file>              # 変更を捨てる（未コミット）
git restore --staged <file>     # addを戻す
```

---

## 8. エージェント（Codex等）への共通ルール

エージェントは以下を厳守すること：

- **勝手に式や方針を変えない**（式は人間が決める）
- 指示が曖昧なら勝手に推測せず、`TODO:` コメントを残して停止する
- 変更は **最小差分**。不要なリファクタや整形はしない
- 追加した機能には **必ずテスト**を付ける
- 既存テストを壊さない。壊す場合は先に人間へ相談（ここでは `TODO` にする）
- 可能な限り **決定的（deterministic）**な出力を維持する（seed固定、順序固定）

---

## 9. エージェントに渡す「作業依頼テンプレート」（推論を減らす）

人間がエージェントへ依頼するときは、必ず次の形で投げる。

```text
[CONTEXT]
- 章: chXX-....
- 目的: （1文で）
- 参照: AGENTS.md と ROADMAP.md の該当節

[GOAL]
- 生成/変更するもの: （箇条書き）
- 非ゴール: （やらないこと）

[FILES]
- 追加: path/to/new_file ...
- 変更: path/to/file ...

[ACCEPTANCE]
- これが通ればOK:
  1) コマンドAの出力が○○
  2) ctest が全パス
  3) pytest が全パス

[COMMANDS]
- 実行するコマンド:
  - cmake ...
  - ctest ...
```

---

## 10. 既知のハマりどころ（先に回避策を書く）

- **埋め込み（rotation system）を落とすと第9章で詰む**  
  → plantri出力の隣接巡回順を保持する設計にすること。
- **mod ふるい用の素数で逆行列計算をしない**  
  → `tau_mod_prime` は「割り切れ確認/合同式チェック」に限定し、抵抗計算は別の素数セットで行う（必要になったら第10章で）。
- **多重辺を後から入れると大改修になりがち**  
  → 辺ID設計・隣接表現は最初から多重辺OKにしておくこと。

---

## 11. ライセンス/第三者コード

- plantri は `third_party/plantri/` 配下に置き、元のライセンス/README を保持する。
- 依存ライブラリは Dev Container にインストールし、バージョンは `docs/ENV.md` に記録する。

---

## 12. 次章（第1章）で作るもの

- `ROADMAP.md`：第1〜第10章のチェックリスト（受け入れ基準込み）
- `SPEC.md`：数式・入力/出力・ファイル形式を固定（AGENTS.mdより厳密）

この2つが揃うまで、エージェントは勝手に大きい実装を始めない。
