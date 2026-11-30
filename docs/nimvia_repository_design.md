# Nimvia・ゲーム統合リポジトリ構成設計書（RSD）

| 項目 | 内容 |
|---|---|
| 文書ID | RSD-001 |
| 版 | 0.1.0 |
| 作成日 | 2026-11-30 |
| 状態 | 現行GitHubツリー確認済み・移行未実施・構成案レビュー前 |
| 基準 | GDDR / GDD / GRS / ERS / GBDD / EBDD / NIDR 各0.1.0 |
| 実装主体 | 本人。ゲーム・エンジンのコードをAIで生成・修正しない |

## 1. 目的と構成方針

既存のNimviaを共通エンジンとして継続し、中世ファンタジー国家運営ゲームを最初の実用作品とする。Nimviaの9分類42領域、同名Facade、GBDDの20論理モジュールの責務を尊重する。新たな汎用エンジンは作らない。

**RSD-D01（提案）：2リポジトリ＋共通ローカル作業領域。** 既存のNimviaリポジトリをエンジンの正本とし、ゲーム本体は別のリポジトリに置く。ジャンル別Kitは最初はゲーム側の独立したソース領域とし、実際に再利用する段階で分離を検討する。IDEはNimviaの構成内に残す。2リポジトリという選択は本人による承認前の案である。

この構成は汎用性、独立した版管理、ゲーム素材の公開範囲、ゲーム開発とエンジン開発の依存方向を分離するためのもの。1リポジトリ構成も技術的には可能だが、既存の公開エンジンと未公開の可能性があるゲームを一緒に管理すると公開範囲を分離しにくい。ゲームリポジトリの公開・非公開は本人が決める。Nimviaの公開状態を勝手に変更しない。

## 2. 現行Nimviaの調査結果

確認対象：[Snoe-haduki/Nimvia](https://github.com/Snoe-haduki/Nimvia) の main。取得した[Gitツリー](https://api.github.com/repos/Snoe-haduki/Nimvia/git/trees/b5d5a962dff684fea58062105d4e47a2c017c7ec?recursive=1) は `b5d5a962dff684fea58062105d4e47a2c017c7ec`（truncated=false）。2026-11-30時点の読み取り結果であり、本人のPC上の未コミット作業・他ブランチは未確認。

```text
Nimvia/
├── Nimvia.nimble
├── README.md
├── src/
│   ├── Nimvia.nim
│   └── Nimvia/
│       ├── Foundation.nim
│       └── Foundasion/
│           ├── core.nim
│           └── core/
│               ├── config/
│               │   └── config.nim
│               └── logging/
│                   └── logging.nim
└── コアエンジンに必要な機能.docx
```

| 確認事項 | 現状 | 対応案 |
|---|---|---|
| ルートFacade | [src/Nimvia.nim](https://github.com/Snoe-haduki/Nimvia/blob/main/src/Nimvia.nim) に9分類のimport/exportがある | 既存分類を維持。実装済みの入口を段階的に接続する |
| Foundation | [Foundation.nim](https://github.com/Snoe-haduki/Nimvia/blob/main/src/Nimvia/Foundation.nim) と `Foundasion/` が混在 | 本人による計画的な名称統一。移動と参照変更を同時に検証 |
| Core | [core.nim](https://github.com/Snoe-haduki/Nimvia/blob/main/src/Nimvia/Foundasion/core.nim) がconfig/errors/events/jobs/logging/memory/threading/time/uuidを参照 | 9領域の構想を維持。未登録の入口・実装は今後本人が作成 |
| config・logging | configファイルは同名の末端配置、loggingファイルは0バイト | Facadeと内部実装の役割を区別する。既存内容を破棄しない |
| Nimble | [Nimvia.nimble](https://github.com/Snoe-haduki/Nimvia/blob/main/Nimvia.nimble) に0.1.0、MIT、srcDir=src、bin=Nimvia、Nim>=2.2.10の記載 | 既存設定を出発点とする。ライブラリと実行入口の分離、依存条件、LICENSE実体を後続で確認 |
| 設計資料 | ルートに既存DOCX | 原本を保存。docsへの整理は本人が行う |

現行ツリーにはFacadeが参照する全分類・全Core領域のファイルが揃っていない。ビルドは実行しておらず、現在の動作可否は未確認。上記は配置の照合であり、コードレビューや自動修正ではない。MITの記載は確認できたが、ライセンス本文や第三者素材の権利処理が完了したことを意味しない。既存DOCXの内容は今回未確認で、削除・上書きを行わない。

## 3. ローカル作業領域

```text
workspace/                         # Gitリポジトリではない親フォルダ
├── Nimvia/                        # 既存Gitリポジトリ
└── continent-game/                # ゲーム用Gitリポジトリ（仮名）
```

`continent-game` は正式名称ではなく仮のフォルダ名。親フォルダをさらにGit管理する必要はない。Nimviaのコピーをゲームのsrcに複製しない。初期はローカルのNimviaを参照して開発し、再現可能なビルドでは承認されたNimviaのタグまたはコミットを指定する。Nimbleの具体的な依存記述・ローカル切替手順はパッケージ化の詳細設計で決め、AIが設定コードを生成しない。

## 4. Nimvia側の目標構成

以下は完成時の論理・物理配置案であり、全てを最初に作成する指示ではない。`Nimvia.nim` と `Nimvia/` は既存の大小文字を維持し、分類名も既存入口に合わせる（Foundasionの表記統一のみ候補）。各分類の同名Facadeは分類ディレクトリの隣に、各領域のFacadeは領域ディレクトリの隣に置く。同名の内部ファイルは機械的に追加しない。

```text
Nimvia/
├── README.md
├── Nimvia.nimble
├── LICENSE                        # 本文は本人が確認・追加
├── .gitignore                     # 本人が記述
├── docs/
│   ├── architecture/              # 汎用エンジン設計の正本（将来）
│   ├── adr/                       # エンジン共通の設計判断
│   ├── modules/                   # 42領域の詳細設計
│   ├── guides/                    # ビルド・利用・移植手順
│   └── legacy/                    # 既存設計資料を保全する候補
├── src/
│   ├── Nimvia.nim                 # 既存公開Facade
│   └── Nimvia/
│       ├── Foundation.nim
│       ├── Foundation/
│       │   ├── core.nim
│       │   ├── core/
│       │   ├── platform.nim
│       │   ├── platform/
│       │   ├── build.nim
│       │   ├── build/
│       │   ├── project.nim
│       │   └── project/
│       ├── Introspection.nim
│       ├── Introspection/
│       ├── Assets.nim
│       ├── Assets/
│       ├── Runtime.nim
│       ├── Runtime/
│       ├── Editor.nim
│       ├── Editor/
│       ├── Integration.nim
│       ├── Integration/
│       ├── Ide.nim
│       ├── Ide/
│       ├── Gameplay.nim
│       ├── Gameplay/
│       ├── Extension.nim
│       └── Extension/
├── apps/                          # 実行入口（最小検証、将来Editor/IDE）
├── assets/                        # 汎用エンジン用の素材・シェーダー
├── examples/                      # ゲーム固有ルールなしの小規模サンプル
├── tests/                         # 単体・統合・決定性・OS互換性
├── benchmarks/                    # CPU/GPU/Tick/RAM/VRAM負荷測定
├── tools/                         # 本人が書く制作・検証用ツール
└── .github/workflows/             # 将来の自動ビルド・検査、本人が記述
```

ビルド生成物、ローカルキャッシュ、ユーザー設定等はGit管理しない。実際のファイル名・パッケージの実行入口はNimbleの動作確認後に確定する。Runtime用の公開入口はEditor/IDEを必須依存にしない。既存の最上位Facadeが9分類を全て読み込む構想については、利用者向けの入口とランタイム最小入口を分ける案を後続ADRで判断する。

## 5. 42領域の配置一覧

各名称は EBDD 2章の名称を維持する。下表の領域ごとに `<領域>.nim` の公開入口と `<領域>/` の内部実装を必要時に設ける。例：`src/Nimvia/Runtime/rendering.nim` と `src/Nimvia/Runtime/rendering/`。全42領域を空のFacadeで一度に用意する必要はない。

| 分類 | 領域数 | 領域名 |
|---|---:|---|
| Foundation | 4 | core, platform, build, project |
| Introspection | 3 | reflection, metadata, serialization |
| Assets | 5 | asset, dependency, import, asset_pipeline, resource |
| Runtime | 4 | rendering, input, ecs, scene |
| Editor | 5 | editor_core, visual_editor, inspector, command, undo_redo |
| Integration | 3 | runtime_editor_bridge, play_mode, livelink |
| Ide | 8 | code_editor, language, scripting, debug, profiler, asset_editor, graph_editor, hot_reload |
| Gameplay | 8 | physics, animation, audio, ui, save, ai, world, networking |
| Extension | 2 | extension_api, plugin |
| 合計 | 42 | EBDDの既存分類を維持 |

`import` はNimの予約語との衝突を検証する必要がある論理名。物理モジュール名は `asset_import` 等の候補を含めて本人が決定し、対応表で追跡する。`build` 等についても名前解決を確認する。大小文字・アンダースコアの違いだけで異なるモジュールを作らず、WindowsとLinux/macOSでのファイル名・モジュール解決差を検査する。

### 5.1 Coreの第一段階の細分化

現行 `core.nim` にある9責務を維持する。ここで挙げるパスは移行後の案である。

| 内部領域 | 主な責務 | 最初に確認すること |
|---|---|---|
| config | 設定の読込・検証・既定値 | 設定の取得と不正値の扱い |
| errors | 共通エラー・失敗通知 | 失敗を呼出側に伝えられる |
| events | 発生した出来事の伝達 | 順序と購読解除 |
| jobs | タスクの登録・実行 | 単一ワーカーでの順次実行 |
| logging | 診断ログ | レベル・出力先・終了時の処理 |
| memory | 資源寿命・メモリ計測 | 初期化失敗時の解放 |
| threading | スレッド・同期の基盤 | jobsとの責務重複を防ぐ |
| time | 実時間・ゲーム時刻の分離 | 固定Tick・一時停止の原理 |
| uuid | 識別子・参照契約 | 永続IDと実行時IDの区別 |

数値演算、正式乱数、命令ログ等は新しい要求だが、Coreの子領域追加または既存領域への配置を詳細設計で決める。ECSの構造変更、ゲーム用スケジューラーの配置、グラフ機構の所属もレビュー対象。エンジンの42という分類数を守ること自体を実装上の制約にはしない。

## 6. ゲーム側の目標構成

```text
continent-game/
├── README.md
├── continent_game.nimble          # 仮名・本人が記述
├── .gitignore
├── docs/
│   ├── design/                    # 既存7文書を同一ディレクトリに保つ
│   ├── adr/                       # ゲームおよびエンジン統合の追加判断
│   ├── modules/                   # M-01〜20の詳細設計
│   ├── testing/                   # テスト仕様・手動試験手順
│   ├── development_roadmap.md     # 後続で作成
│   └── technical_learning_roadmap.md
├── src/
│   ├── continent_game.nim         # ゲーム実行入口（仮名）
│   ├── game/                      # 固有ゲームルール、M-01〜20
│   │   ├── session/
│   │   ├── world/
│   │   ├── territory/
│   │   ├── population/
│   │   ├── character/
│   │   ├── city/
│   │   ├── economy/
│   │   ├── logistics/
│   │   ├── infrastructure/
│   │   ├── research/
│   │   ├── governance/
│   │   ├── diplomacy/
│   │   ├── military/
│   │   ├── exploration/
│   │   ├── automation/
│   │   ├── wildlife/
│   │   ├── outcome/
│   │   ├── profile/
│   │   ├── presentation/
│   │   └── persistence/
│   └── kits/                      # 実際に再利用可能になった機構のみ
│       ├── simulation/
│       ├── strategy/
│       ├── city_building/
│       └── rpg/
├── content/                       # 公式の宣言データ
│   ├── definitions/               # 種族、職業、技術、魔法、建築、資源など
│   ├── maps/                      # 固定大陸・地形・郡境
│   ├── scenarios/                 # 開始条件・任意ストーリー
│   ├── localization/              # 表示文・説明文
│   └── tutorials/                 # チュートリアル定義
├── assets/                        # ゲーム専用の承認済み制作素材
│   ├── models/
│   ├── textures/
│   ├── animations/
│   ├── audio/
│   ├── fonts/
│   └── ui/
├── mods/                          # 公式のサンプルMODのみ管理
├── tests/                         # ゲーム固有のテスト
├── benchmarks/                    # 世界規模別・長期進行検証
├── tools/                         # ゲーム専用制作ツール、将来のMOD GUI
└── .github/workflows/             # 将来の自動ビルド・検査
```

M-01〜20の順序と各ディレクトリはGBDD 1.2に対応する。複合名称（例：M-10 Research / Magic）の細部は責務に合わせて内部で分ける。ゲームの正式な名前、Nimbleパッケージ名、実ファイル構成は未確定。`src/game/` 内の共通入口の細部はエンジンと同じFacade方針を必要に応じて採用する。

### 6.1 依存関係の制約

- ゲーム本体 → Kit → Nimviaの公開契約。ゲーム本体からNimvia公開契約への直接依存も認める。
- Nimvia → ゲーム本体、Kit → ゲーム固有ルール、ゲームRuntime → IDEの必須依存は禁止する。
- Kit間の依存は非循環とし、ゲーム固有の相互作用はゲーム本体で調停する。Kitを使わない初期実装も許容し、使える機構ができた時に抽出する。
- 表示専用データと正式状態、エンジンの開発者向けPluginとゲームのデータMODを分離する。
- エンジンとゲームの間の変更は、公開契約・版・対応テストで管理する。内部実装ファイルの直接参照を増やさない。

## 7. 既存設計文書の正本

既存7ファイルは相対リンクで相互参照するため、ゲーム側 `docs/design/` にまとめて配置する案とする。今回のゲーム向けERS・EBDDはNimvia全製品の仕様ではなく、要求プロファイルである。Nimviaの汎用仕様を作る際はゲーム側の要求IDと対応付け、同じ文書を別リポジトリで独立改訂しない。

| ファイル | 主な正本・役割 |
|---|---|
| game_design_decision_record.md | 採否・将来・未決定の根拠 |
| game_design_document.md | ゲーム企画 |
| game_requirements_spec.md | ゲーム要求（GR等） |
| engine_requirements_spec.md | 本ゲーム向けエンジン要求（EF/EQ/EX等） |
| game_basic_design.md | ゲーム構造（M-01〜20） |
| engine_basic_design.md | Nimviaとの統合設計（本ゲーム向け） |
| nimvia_integration_decision.md | 統合決定（INT-001〜005） |
| nimvia_repository_design.md | 今回の構成案・移行計画 |

Nimvia側の `docs/architecture/` には後続で汎用設計の正本を置く。ゲーム側の文書を参照する必要がある際は、参照先の版・要求IDを記載する。ゲーム側が非公開なら、公開Nimviaに非公開情報を含む文書をコピーしない。設計文書・ADR・詳細設計の変更は既存IDを保ったまま改訂し、採否・検証結果・移行への影響を記録する。

## 8. Git管理対象と非対象

| 種別 | 管理方針 |
|---|---|
| 本人作成のソース、テスト、設定、ワークフロー | Git管理 |
| Markdown設計、ADR、手動検証手順 | Git管理 |
| 正式コンテンツ、軽量な試験用素材 | ライセンス確認後にGit管理 |
| 大きな3D・音声・テクスチャ原本 | 容量と配布権を確認し、Git LFSまたは別素材保管を選ぶ（未決定） |
| 生成済み実行ファイル、Nimキャッシュ、変換済み素材 | 原則Git対象外、再生成可能な構成にする |
| セーブ、バックアップ、個人キャラクター、ユーザーMOD | Git対象外。実行時データ領域に保存 |
| 秘密鍵、トークン、個人設定、クラッシュダンプ | Git対象外。診断共有前に個人情報を除去 |
| 小規模なテストfixture | 意図的に管理。匿名・再現可能な入力に限定 |

保存先はOSのユーザーデータ領域をPlatform経由で決める。リポジトリの相対位置をゲーム実行時の必須条件にしない。第三者ライブラリ・素材は出所・ライセンス・版・配布条件を記録。初期は外部ライブラリを利用する方針を維持する。

## 9. テスト・ベンチマーク配置

| 対象 | Nimvia | ゲーム |
|---|---|---|
| unit | ID・時計・ECS・数学・RHIの契約 | 生産・領有・人口等の計算 |
| integration | 起動・入力・描画・素材・保存基盤 | 建設→生産→物流→消費の連携 |
| determinism | 同じ入力・乱数・ワーカー数違い・OS違いの状態比較 | 同じ世界・命令ログの正式結果比較 |
| compatibility | Windows / Linux / macOS | セーブ、MOD構成、依存版の互換性 |
| fixtures | 小規模な汎用シーン・素材 | 小規模の郡・住民・資源データ |
| benchmarks | 描画・メモリ・Tick・ECSの負荷 | 数百郡からの段階的拡大・長期進行 |

テストコード、ビルドスクリプト、CI設定は本人作成を基本とする。AIによるレビュー・デバッグ支援の詳細範囲はGRS DEV-003に従い未決定。自動化は本人作成済みのコードのビルド・テスト・静的検査等を実行するもので、AIによるソース生成・修正は導入しない。

## 10. 移行手順（本人が実施する作業）

| 段階 | 作業 | 完了条件 |
|---|---|---|
| R0 | ローカル作業状態・未コミット変更・ブランチ・設計資料を確認しバックアップ | 既存データが失われないことを確認 |
| R1 | 2リポジトリ構成、ゲームの仮名・公開範囲、大小文字規約を承認 | 本人が移行方針を選択 |
| R2 | `Foundasion` と `Foundation` の表記を本人が統一し、参照箇所を確認 | Git差分に意図しない削除なし。ファイル名・import解決の確認 |
| R3 | 既存のルートFacadeとCoreの入口を見直し、実装済み部分から接続 | 最小構成のビルド・起動を本人が確認（不足部分は本人が実装） |
| R4 | Nimvia側に最小のdocs/tests/examples用領域を用意し、既存設計資料を保全 | 正本と配置が確認できる |
| R5 | ゲーム用リポジトリを本人が作成し、docs/designに設計文書を配置 | 相対リンクを維持。公開範囲を確認 |
| R6 | Nimviaを参照するゲームの最小試作を本人が記述 | 同一版のNimviaで最小起動を確認 |
| R7 | 必要になった領域を順次追加、タグ/コミットに依存版を固定 | エンジン単体とゲームのテストが独立して実行可能 |

R2は単独の小さな変更として扱う。大文字小文字のみの変更ではGitとOSの挙動に注意し、必要なら一時名を経由して追跡された名称変更を行う。移行前の原本・履歴を残し、変更前後のファイル一覧を比較する。既存ビルドが成功していることを前提にしない。

### 最初に全ディレクトリを作らない

初期に必要なのはCore・Platform・最小Rendering・Inputと、それらを検証する小さな実行入口、設計・試験用の領域だけ。残りは実装が必要になってから追加する。Gitは空ディレクトリを追跡しないので、完成形のツリーをそのまま空フォルダで再現する必要はない。42領域の一覧は設計書で管理できる。

## 11. 開発と版管理

初期はNimviaとゲームそれぞれ独立したmainと作業ブランチで管理する案。変更の単位は一つの責務・不具合・設計判断とし、ゲームとエンジンを同時に変更する場合は両方のコミットIDを記録する。エンジンの公開APIの変更時は対応するゲーム版を明示する。互換性ルール、正式リリース、タグ規則、CI対象OSは後続の設計で決定する。Windows主開発の可能性を考慮しつつ、Linux/macOSのパスと大小文字、GPU互換性は早い段階から試験する。

## 12. 未確定・未検証事項

- 2リポジトリという物理分割、ゲーム名称・公開範囲、ファイル名規約、Facadeの最終形。
- Nimviaの既存DOCXの詳細、ローカル作業、別ブランチ、最新の個別設計判断との照合。
- Nimバージョンの正式固定、Vulkan最低機能、macOS互換層、外部ライブラリ、Nimbleのパッケージ化・依存固定方法。
- Kitをどの段階で独立配布するか、素材の保管・LFS・ライセンス、CI、数値・保存形式。
- ビルド、実行、性能、OS互換性は未検証。実リポジトリの編集、コミット、ファイル生成・移動、実装コード作成は実施していない。

次の文書は統合開発ロードマップ。N0〜N7の各段階を実装単位・先行知識・完了条件に分解し、その後、本人がコードを書くための技術学習ロードマップを作る。

## 13. 改訂履歴

| 版 | 日付 | 内容 |
|---|---|---|
| 0.1.0 | 2026-11-30 | GitHub mainのツリー・入口を確認し、Nimviaとゲームの統合構成・移行手順を提案 |
