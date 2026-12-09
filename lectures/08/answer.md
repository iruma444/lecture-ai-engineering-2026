# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP 1（run `9975018`）は合格（段階0: `28 passed`・ベースライン差分なし、段階1: 3/3合格、`pass_rate=1.00`, `citation_rate=1.00`, 終了コード `0`）。STEP 2（run `出典の指示なし`）は `pytest -q` が `28 passed`（終了コード `0`）で通った一方、ゲート段階1で 3/3 不合格（すべて「出典 ✗」「根拠の回 ✗」で `pass_rate=0.00`, `citation_rate=0.00`, 終了コード `1`）。STEP 3（`git restore app/agent.py` 後、run `元に戻した`）は段階0の差分が「なし」に戻り、段階1も 3/3 合格（`pass_rate=1.00`, `citation_rate=1.00`, 終了コード `0`）に回復した。
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：MLflow の run 比較で STEP 1（`9975018`）と STEP 2（`出典の指示なし`）で異なった設定パラメータは `instructions_sha`（`b922c00126d0` → `f5b3ae3f5037`）と `git_dirty`（`False` → `True`）のみで、`model`・`tools_sha`・`index_sha`・`eval_set_sha` は一致していた。また STEP 2 の 3 件のトレースで `search_materials` span を確認したところ、いずれも検索エラーなく 5 件ずつ `lecture` と `page`（例：第1回 p.34, 54 等、第2回 p.52, 51 等、第3回 p.12, 18 等）を返していたため、原因は検索や環境ではなく `app/agent.py` の `INSTRUCTIONS` から出典記載の指示を削除したことだと切り分けられた。
- 気づき・疑問：TestModel を使う単体テスト（段階0）は `28 passed` で素通りするプロンプトの退行（`citation_rate` 1.00 → 0.00）を、段階1の決定論的ルール検査と MLflow の条件指紋・トレース記録の組み合わせで確実に止めて原因箇所まで切り分けられることを確認した。また、問題の修正時にまず `git restore` でベースライン合格状態に戻す手順の有効性も確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
  - 【基礎】コードは変更せず、`AIE_MODEL=gemini-3.1-flash-lite` を設定して `uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name 予備モデル`（3回×3問＝計9件）を実行し、公式ベースライン（[data/eval/lec08_baseline.json](../../data/eval/lec08_baseline.json)）および同日実行した STEP 1（`gemini-3.5-flash-lite`）の MLflow 記録と比較した。
  - 【実装】[app/gate.py](../../app/gate.py) に `CITATION_PAGES` / `PAGE_RANGE` / `extract_cited_pages` を追加し、`check_answer` で回答内の全出典 `(回, ページ)`（`p.51, p.52` 等の複数ページ列挙および `p.20-21` 等の範囲表記を含む）が検索結果 `retrieved` に含まれるかを検証するルール `"cited_pages_retrieved"`（`CHECK_NAMES` 表示名 `"出典のページ"`）を実装し、[tests/test_gate.py](../../tests/test_gate.py) に `test_cited_pages_retrieved_rule` を追加した。
  - 【発展】[lectures/08/gate.yml](gate.yml) の内容を自分の fork（`iruma444/lecture-ai-engineering-2026`）の `.github/workflows/gate.yml` として `lec08` に配備し、Actions secret に `GEMINI_API_KEY` を設定した。`lec08-gate-test` ブランチで `app/agent.py` から出典指示1行を削除した変更を push して検証用 PR #7（`lec08-gate-test` → `lec08`）を作成し、Actions での `✗` 停止確認後に `git revert --no-edit HEAD` を push して `✓` 回復を確認し、PR #7 をマージせずクローズした。
- 結果：
  - 【基礎】段階0は `28 passed` で通過し、「ベースラインから変わったもの: モデル」と検知された。段階1は 429/503 エラー・再試行ともに 0 回で全 3 回・計 9 問すべて合格（終了コード `0`、`model_version=gemini-3.1-flash-lite`）。
  - 定量比較（9問計 / 1問あたり）：`pass_rate = 1.00 ± 0.00`・`citation_rate = 1.00 ± 0.00`・`expected_lecture_rate = 1.00`・`search_error_rate = 0.00`（ベースラインと同等）。`requests_per_question = 2.00`（ベースライン `2.33`）・`searches_per_question = 1.00`（同 `1.33`）、`latency_sec` は平均 `4.50` 秒・中央値 `4.34` 秒・最大 `5.76` 秒（ベースライン平均 `2.59` 秒、同日 STEP 1 実測は平均 `4.60` 秒・中央値 `4.01` 秒・最大 `6.29` 秒）。トークン数・推定コスト（9問計）は入力 `22,033` / 出力 `2,361` tokens・`$0.009050`（ベースラインは入力 `31,980` / 出力 `1,864` tokens・`$0.014254`）。
  - 切り替え適否の判断：**障害時（429/503 多発時）の切り替え先として実用可能（採用可）**。合格率・出典付与率・検索エラー率のいずれも 100% 基準を満たし、追加検索を抑えた分だけ応答回数・入力トークン数・推定コストもベースラインを下回った。また公式ベースライン（2.59 秒）より応答時間は長いものの、同環境・同時帯の `gemini-3.5-flash-lite` 実測（平均 4.60 秒・最大 6.29 秒）と同等かつ最大値が抑えられていた。
  - 【実装】確認コマンドは `p.52` で `'cited_pages_retrieved': True`、未検索の `p.99` で `'cited_pages_retrieved': False` を返した。`uv run pytest -q` は `29 passed`（12.13s）で全件合格。`uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加` は段階0（`29 passed`, 差分なし）・段階1ともに全3問が `出典のページ ✓` を含め合格した（終了コード `0`、`pass_rate=1.00`, `citation_rate=1.00`, `requests_per_question=2.33`, `latency_sec=4.63s` / 中央値 `3.99s` / 最大 `6.41s`, 入力 `10,568` / 出力 `635` tokens, `$0.004758`）。
  - 【発展】検証用 PR #7（https://github.com/iruma444/lecture-ai-engineering-2026/pull/7 ）上の GitHub Actions 実行結果は以下の通り遷移し、マージせずにクローズした（`state=closed`, `merged_at=null`）。
    - 出典削除コミット `e06b8fc`（Run [#48204306548](https://github.com/iruma444/lecture-ai-engineering-2026/actions/runs/48204306548)）：`段階0` は `success`、`段階1` は **`failure`（終了コード `1`）**、`未登録通知` は `skipped` で意図どおり PR ゲート不合格（`✗`）。
    - `git revert` コミット `59af50c`（Run [#48204473805](https://github.com/iruma444/lecture-ai-engineering-2026/actions/runs/48204473805)）：`段階0`・`段階1` ともに **`success`（終了コード `0`）**、`未登録通知` は `skipped` で合格（`✓`）に回復。（なお初回試行時は Actions Secret の設定不備により終了コード `2` が発生したが、有効なキーへ更新後の再検証で期待どおり `1` → `0` の動作を確認した。）
- 気づき・疑問：
  - 【基礎】同じモデルでも測定タイミングやネットワーク条件でレイテンシが大きく変わるため、古い静的なベースライン平均値（2.59 秒）だけでなく、中央値・最大値および同時期に計測した既定モデルの実測 run と並べて比較することが重要だと分かった。また `requests_per_question` が `2.00` に下がるとコンテキストへの検索結果投入が減り、入力トークン・コスト削減に直結することも確認できた。
  - 【実装】実際の回答では「第2回・PDF p.51, p.52」の複数ページや「第3回・PDF p.20-21」の範囲表記が現れる一方、「第2回・PDF p.52、5つの工程」のように後続本文に数字が続く場合もあるため、文字種の先読み否定でページ番号と本文中の数字を切り分ける正規表現設計が必要だった。なお本ルールは検索済みページとの一致のみを見るため、取得ページ内の記述の解釈誤りを防ぐには意味評価との併用が必要になる。
  - 【発展】このゲートを変更する側が勝手に緩められないようにするには、①保護対象ブランチに **Branch Protection / Rulesets** を設定して `品質ゲート` ステータスチェックの通過（Required status checks）と PR レビュー承認を必須にし管理者含め直押し・バイパスを禁止すること、② **`CODEOWNERS`** ファイル（`.github/CODEOWNERS`）に `.github/workflows/`、`app/gate.py`、`data/eval/`、`tests/test_gate.py` を登録し「Require review from Code Owners」を有効化してゲート本体や評価データ・ワークフローの変更を特定責任者の承認なしにマージできなくすること、の 2 点が必要になる。また、シークレット不備による終了コード `2` と品質劣化による終了コード `1` の違いを切り分ける上で `app/gate.py` の終了コード設計と Actions のステップ分離が有効であることも実体験できた。
