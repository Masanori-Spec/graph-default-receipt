# GraphDefaultReceipt — DOT依存関係図の暗黙属性を選択復元

[配布ZIPをダウンロード](./GraphDefaultReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Graphviz DOTで業務フロー・依存関係図を生成し直すと、ノード・辺の宣言内容が似ていても、宣言順、既定属性、サブグラフ移動や strict の重複辺によって、各ノード・辺が実際に持つ属性が変わる場合があります。

例えば node [color=red]; a; node [color=blue]; b; の a は red です。再生成時に blue の既定宣言へまとめて a; b; と書くと a も blue になります。色やラベルが作業状態を示す図では、単なる整形が意味変更になり得ます。

**GraphDefaultReceipt** は明示された旧/候補DOTとSHA-256付き契約を比較し、指定した既存ノード/辺の属性観測を再現する無料オフラインCLIです。候補の元テキストを一字も置き換えず、グラフ終端直前に必要な属性の明示宣言だけ追加します。候補のノード/辺集合・サブグラフ所属、非選択属性、グラフ属性、既定宣言を保持します。

English: README.en.md · 技術と一次資料: METHODS.md · 実検証: VERIFICATION.md · MIT: LICENSE

## すぐ試す

Python 3.10以上、標準ライブラリのみ。Windowsでは必要に応じて py -3 を使用してください。

    python graphreceipt.py inspect examples/01_default_order/candidate.dot
    python graphreceipt.py plan examples/01_default_order/before.dot examples/01_default_order/candidate.dot examples/01_default_order/contract.json my-review
    python graphreceipt.py undo my-review/repaired.dot my-review/undo.json recovered.dot

新しい my-review ディレクトリに report.json、READYなら repaired.dot と undo.json。HOLDはreport.jsonのみ。既存出力・元入力を上書きしません。終了コード0=成功、2=不正入力またはI/Oエラー、3=HOLD。

主例は a の audit_status と color が既定宣言の順番変更で変わった状態です。復元は a の既存ノード宣言に対して明示属性を追記するだけ。b と辺は候補のまま。examples/01_default_order の before.svg、candidate.svg、repaired.svg は実Graphvizが描画した合成図です。

23例の一覧は examples/summary.json。既定順、暗黙ノード作成、strict重複辺、サブグラフ/入れ子、空文字と未宣言の区別、改名、自己ループ、辺連鎖、グラフ属性保持、UTF-8ラベル、HOLDなどを収録しています。

## 契約の作り方

inspect は各entityの属性の値と由来（作成時default、explicit、宣言済みだが空のempty-global、未宣言undeclared）、候補の階層所属・SHA-256を返します。次の契約例のハッシュを実値に置き換えてください。

    {
      "schema": 1,
      "old_sha256": "<旧DOT SHA-256>",
      "candidate_sha256": "<候補DOT SHA-256>",
      "selections": [
        {
          "kind": "node",
          "old": ["a"],
          "candidate": ["a"],
          "attributes": ["audit_status", "color"]
        },
        {
          "kind": "edge",
          "old": ["a", "b"],
          "candidate": ["a", "b"],
          "attributes": ["audit_route"]
        }
      ]
    }

ノードは1要素（ID）、辺は2要素（tail, head）の配列。strict digraph に限るため同じ方向の端点組が一意の辺です。明示されれば旧/候補名の違いも可。選択はentityごとの一対一で、属性名を指定します。

- 保存属性値の正確な文字列一致（空文字と未宣言 null を区別）。標準描画属性の見た目・計算された位置/色/HTMLなどを比較するものではありません
- 既定属性は各entityが**最初に作成された時点**のscope既定を継承。後続の既定宣言を既存entityに適用し直しません。既存entityの明示属性は更新
- 同じkindで新たな属性名が宣言されると、他の既存entityにも空文字属性が現れるため、未宣言→宣言済みの副作用に注意。候補に未宣言の属性追加は、そのkindの全entityで該当属性が選択されかつ全期待値が非nullの場合だけ許可
- 既に宣言された属性を未宣言に戻すには全体宣言の除去が必要なので、追記方式ではHOLD。欠落entityや選択間の副作用、資源制限でも全体HOLD
- 相違のある各選択セルを明示し、同一entityの変更を1文にまとめます。既存の属性名を削除したり、別の既定宣言へ書き換えたりしません。新属性追加により暗黙の空値も一致する場合を含め、追記は明示監査を優先し、大域的最少文数や最少バイト数の最適化は行いません
- 非選択の全既存entity/属性値、候補階層所属、候補の既定宣言・graph属性を再比較してから出力。HOLDで report.json に成立した部分計画があっても適用されません

undo.json は候補ハッシュ、出力ハッシュ、追加したバイト列とオフセットだけを保持します。指定挿入が一致する出力から取り除き、候補原本全体のSHA-256を照合して完全復元。無変更なら候補ファイル全体が完全一致します。

## 対象範囲

- strict digraph と単純な名前付きルート、単純ASCII ID（英字または_開始、英数字/_、最大64文字、予約語以外）
- 名前付きサブグラフ（最大16、深さ4）、単純ノード文、同方向strict辺文、単純端点連鎖、node/edge/graph 既定属性文、複数属性リスト、コメント // と /* ... */。各文はセミコロン必須、空文・同名scope再開は不可
- 文字列値は印字可能UTF-8、120文字以内、二重引用符・バックスラッシュ・山括弧不可。属性名は audit_[a-z0-9_]{1,32} または下記
  - node: label/color/fillcolor/fontcolor/shape/style/penwidth/fontsize/tooltip
  - edge: label/color/fontcolor/style/penwidth/fontsize/weight/constraint/tooltip/arrowhead/arrowtail
  - graph: label/color/fillcolor/fontcolor/style/fontsize/rankdir/rank/splines/bgcolor（保持対象、契約での直接編集なし）
- 1ファイル256 KiB、最大64ノード、128辺、512文、node/edge各最大32属性名、選択最大192entity
- 無向/非strict多重辺、HTMLラベル、escape、引用ID、数値ID、port、匿名/再開subgraph、subgraphを端点にする辺、式、外部画像/URL/ファイル参照、任意DOTは対象外。実グラフの秘匿・安全性や描画の正当性は保証しません
- Graphvizの描画ツールはアプリに不要。検証のみに既設Graphvizを使用します。選択観測はlibcgraphの保存文字列。dot_jsonは描画既定ラベルを追加する場合や、clusterにlibcgraph上直接所属しない誘導辺を含める場合をGraphviz 2.42.4で実測したため、JSON表示だけでは属性宣言/所属の正解にしません
- 他Graphviz版・OS・実需要、大規模グラフの性能、画像の見た目の一致は未検証。保存属性が同じでもグラフ全体の配置は変わり得ます。SHA-256は入力照合・逆変換用で契約の真正性を保証しません。I/O障害時の原子的な複数ファイル保存は保証しません

## 再検証

CLI自体はGraphviz不要。独立検証は既に設置された Graphviz dot と libcgraph を利用し、実ネイティブ値・所属と直接API更新、dot_jsonエクスポート、実SVG出力を確認します。

    python -B tests/oracle.py
    python -B tests/guards.py

examples を再生成する場合は既存フォルダを別名へ退避し、python -B tests/fixtures.py を実行。verification/ に検証結果を保存しています。
