# apeiron-concept

apeiron は、写真作品ができるまでの思考や迷い、選択を記録し、後の制作で再び使えるようにするための道具です。

たとえば、シリーズから一枚の写真を外したとき。その写真と、外した理由を半年後に見返せたら、別の並びで生かせるかもしれません。そんな制作の往復を支える仕組みを考えています。

## 資料

| 文書 | 位置づけ |
| --- | --- |
| [apeiron log のステートメント](concept/statement.md) | 決定｜制作思想 |
| [写真作品の制作フロー](research/photography-workflow.md) | 作者の制作実態と、今後残したい記録 |
| [理想の制作フロー（To-Be）](research/photography-workflow-to-be.md) | 提案｜記録を写真制作、調査、執筆に生かす |
| [写真制作のギャップ分析](research/photography-gap-analysis.md) | 現在の困り具合、今後の必要性、初版の検証案 |
| [バージョンの付け方](development/versioning.md) | 4 桁の意味と更新例 |
| [本体のリリース規約](development/release-policy.md) | 公開単位・タグ・制作で使う版の決定、更新と復旧の手順案 |
| [Ver.1.0.0.0 要件と完成条件](requirements/v1.md) | 初版の範囲、全 13 試験、正式版の完成判定 |
| [性能要件と動作環境](requirements/performance.md) | 対象 OS、評価規模、複数フォルダとアーカイブの方針 |
| [写真のセレクトで守りたい要件](requirements/first-workflow.md) | 決定した要件、操作例の提案、未決事項 |
| [開発の進め方](development/workflow.md) | 設計、レビュー、実装の分担 |
| [技術候補の一次比較](development/technology-selection.md) | 試作する 2 案と保守性の比較方法 |
| [技術選定用プロトタイプ実装仕様書](development/prototype-spec.md) | Claude 向けの実装範囲、共通試験、計測、返却物 |
| [技術選定の比較基準と残りの設計課題](development/remaining-guidelines.md) | 試作範囲・評価配分の決定と検討順の提案 |
| [AI 協働規約](development/ai-collaboration.md) | 実装の裁量、相互レビュー、意思決定、引き継ぎ、制作素材の利用、検証結果の報告 |
| [データ互換性規約](development/data-compatibility.md) | 保存形式、識別子、日時、Markdown の互換性、外部編集と再構築 |
| [データ保護規約](development/data-protection.md) | 日常のバックアップ、復元、障害時の対応、診断情報 |
| [本体の開発運用規約](development/operations.md) | 本体の初期設定、課題管理、AI の操作権限、レビューとマージ |
| [変更手順](CONTRIBUTING.md) | GitHub Flow と PR の書き方 |
| [ChatGPT・Claude 共通作業ルール](AGENTS.md) | 仕様の確認、公開範囲、レビューと引き継ぎ |

このリポジトリには、制作の目的、要件、設計とその判断理由を残します。実装に依存する環境構築手順やテストの実行方法は、本体のリポジトリで管理します。

## メモ、制作ノート、apeiron log

**メモ** は、日常の気付きや撮影時の判断をその場で短く残す記録です。**制作ノート** は写真作品のテーマやセレクトの判断を残す場所です。**apeiron log** はソフトウェア自体の制作過程を記録します。採用した判断と理由は[意思決定一覧](DECISIONS.md)からたどれます。

**決定**　本体は新規開発とし、apeiron-lite は参考資料として扱います。[2 案の試作](development/technology-selection.md)を比較して採用技術を決めます。本体リポジトリの開設先は未決です。

## レビューする方へ

初版の範囲は[要件と完成条件](requirements/v1.md)で確認できます。制作の流れに抜けや矛盾があれば該当箇所と影響を教えてください。資料から判断できないことは、仕様を決める前に作者本人に質問してください。公開の場では未発表の素材や個人の予定を扱わないでください。

## 利用にあたって

apeironは個人の写真制作のために作り、無料で公開しています。個別の要望や不具合の修正には対応しないことがあります。ライセンス（Apache License 2.0）の範囲で、自由に変更してお使いください。
