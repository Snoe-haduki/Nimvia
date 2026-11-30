# Nimvia 42大エンジン別・自力実装相談プロンプト集
版 0.1.0／2026-12-01

既存の EBDD 第2章・RSD 第5章に従った42個の独立したプロンプト。番号は索引であり、開発順ではない。設計済みのCoreと、それ以外の未詳細設計の領域を区別する。

## 使用方法
1. 対象のエンジンのMarkdownファイルを開き、本文のプロンプトを新しいチャットにコピーする。
2. `engine_basic_design.md`、`engine_requirements_spec.md`、`nimvia_repository_design.md`、該当する詳細設計書、必要に応じて開発・学習ロードマップを添付する。Coreでは個別詳細設計書と `core_engine_integration_review.md` を添付する。
3. 対象Nimファイル・学習モード・使用環境・現在の進捗を記入する。未指定なら最初のファイルを相談する。
4. 1ファイルずつ設計・実装相談を行い、自分でコードを書いて試験する。新しいチャットでは前回の実装状況を共有する。

物理パスはRSDの移行後候補。実ファイルや共有チャット原本を再調査したものではない。実装時期は開発ロードマップへの参考対応であり、確定の作業順ではない。

## 一覧
| No. | 分類 | エンジン | ファイル |
|---:|---|---|---|
| 01 | Foundation | Core | [01_core_prompt.md](Foundation/01_core_prompt.md) |
| 02 | Foundation | Platform | [02_platform_prompt.md](Foundation/02_platform_prompt.md) |
| 03 | Foundation | Build | [03_build_prompt.md](Foundation/03_build_prompt.md) |
| 04 | Foundation | Project | [04_project_prompt.md](Foundation/04_project_prompt.md) |
| 05 | Introspection | Reflection | [05_reflection_prompt.md](Introspection/05_reflection_prompt.md) |
| 06 | Introspection | Metadata | [06_metadata_prompt.md](Introspection/06_metadata_prompt.md) |
| 07 | Introspection | Serialization | [07_serialization_prompt.md](Introspection/07_serialization_prompt.md) |
| 08 | Assets | Asset | [08_asset_prompt.md](Assets/08_asset_prompt.md) |
| 09 | Assets | Dependency | [09_dependency_prompt.md](Assets/09_dependency_prompt.md) |
| 10 | Assets | Import | [10_import_prompt.md](Assets/10_import_prompt.md) |
| 11 | Assets | Asset Pipeline | [11_asset_pipeline_prompt.md](Assets/11_asset_pipeline_prompt.md) |
| 12 | Assets | Resource | [12_resource_prompt.md](Assets/12_resource_prompt.md) |
| 13 | Runtime | Rendering | [13_rendering_prompt.md](Runtime/13_rendering_prompt.md) |
| 14 | Runtime | Input | [14_input_prompt.md](Runtime/14_input_prompt.md) |
| 15 | Runtime | ECS | [15_ecs_prompt.md](Runtime/15_ecs_prompt.md) |
| 16 | Runtime | Scene | [16_scene_prompt.md](Runtime/16_scene_prompt.md) |
| 17 | Editor | Editor Core | [17_editor_core_prompt.md](Editor/17_editor_core_prompt.md) |
| 18 | Editor | Visual Editor | [18_visual_editor_prompt.md](Editor/18_visual_editor_prompt.md) |
| 19 | Editor | Inspector | [19_inspector_prompt.md](Editor/19_inspector_prompt.md) |
| 20 | Editor | Command | [20_command_prompt.md](Editor/20_command_prompt.md) |
| 21 | Editor | Undo/Redo | [21_undo_redo_prompt.md](Editor/21_undo_redo_prompt.md) |
| 22 | Integration | Runtime Editor Bridge | [22_runtime_editor_bridge_prompt.md](Integration/22_runtime_editor_bridge_prompt.md) |
| 23 | Integration | Play Mode | [23_play_mode_prompt.md](Integration/23_play_mode_prompt.md) |
| 24 | Integration | LiveLink | [24_livelink_prompt.md](Integration/24_livelink_prompt.md) |
| 25 | Ide | Code Editor | [25_code_editor_prompt.md](Ide/25_code_editor_prompt.md) |
| 26 | Ide | Language | [26_language_prompt.md](Ide/26_language_prompt.md) |
| 27 | Ide | Scripting | [27_scripting_prompt.md](Ide/27_scripting_prompt.md) |
| 28 | Ide | Debug | [28_debug_prompt.md](Ide/28_debug_prompt.md) |
| 29 | Ide | Profiler | [29_profiler_prompt.md](Ide/29_profiler_prompt.md) |
| 30 | Ide | Asset Editor | [30_asset_editor_prompt.md](Ide/30_asset_editor_prompt.md) |
| 31 | Ide | Graph Editor | [31_graph_editor_prompt.md](Ide/31_graph_editor_prompt.md) |
| 32 | Ide | Hot Reload | [32_hot_reload_prompt.md](Ide/32_hot_reload_prompt.md) |
| 33 | Gameplay | Physics | [33_physics_prompt.md](Gameplay/33_physics_prompt.md) |
| 34 | Gameplay | Animation | [34_animation_prompt.md](Gameplay/34_animation_prompt.md) |
| 35 | Gameplay | Audio | [35_audio_prompt.md](Gameplay/35_audio_prompt.md) |
| 36 | Gameplay | UI | [36_ui_prompt.md](Gameplay/36_ui_prompt.md) |
| 37 | Gameplay | Save | [37_save_prompt.md](Gameplay/37_save_prompt.md) |
| 38 | Gameplay | AI | [38_ai_prompt.md](Gameplay/38_ai_prompt.md) |
| 39 | Gameplay | World | [39_world_prompt.md](Gameplay/39_world_prompt.md) |
| 40 | Gameplay | Networking | [40_networking_prompt.md](Gameplay/40_networking_prompt.md) |
| 41 | Extension | Extension API | [41_extension_api_prompt.md](Extension/41_extension_api_prompt.md) |
| 42 | Extension | Plugin | [42_plugin_prompt.md](Extension/42_plugin_prompt.md) |
