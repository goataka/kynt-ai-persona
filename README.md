# kynt-ai-persona

勤怠管理システム [kynt-ai](https://github.com/goataka/kynt-ai) の仮想ユーザー（ペルソナ）と、その立場から行うフィードバックを管理するリポジトリです。

このリポジトリは Muse 側で管理・運用します。kynt-ai 本体の開発（Claude 側）とは分けて持ちます。

## なぜ分けるのか

これまでのフィードバックは、開発側から依頼された形（見てほしい観点・手順・返し方を指定された試用）に沿って行ってきました。
その形では、開発側が想定した利用者像と観点の範囲でしか気づきが出ません。

このリポジトリでは順序を逆にします。

1. システムが想定する利用対象を、こちら（仮想ユーザー側）で先に想定する
2. その想定を会社・部署・役割・勤務形態の異なるペルソナとして具体化する
3. フィードバックは、依頼の観点ではなく「そのペルソナが日常業務を回せるか」から出す

開発側からの依頼は、試用のきっかけとしては受け取りますが、ペルソナの定義と評価の軸は依頼内容に寄せません。

## 構成

| 場所 | 内容 |
|---|---|
| [docs/charter.md](docs/charter.md) | 整理：目的、原則、やること・やらないこと |
| [docs/feedback-operation.md](docs/feedback-operation.md) | フィードバックの運用：選び方、記録の形、伝え方 |
| [docs/verification-playbook.md](docs/verification-playbook.md) | 定期検証の手引き：会社マトリクス、重複回避の台帳、検証手順、指示テンプレート、投稿ルール |
| [docs/business-scenarios.md](docs/business-scenarios.md) | 業務シナリオ集：共通シナリオと会社別シナリオ（目的、登場人物、流れ、判断、影響） |
| [docs/business-calendar.md](docs/business-calendar.md) | 業務カレンダー：日次・週次・月次・年次の業務と、会社ごとの繁忙・特有の行事 |
| [personas/index.md](personas/index.md) | ペルソナ一覧とカバー範囲の表 |
| [personas/phase-roles.md](personas/phase-roles.md) | 選定・導入・運用の段階ごとの役割と、会社ごとの担当者 |
| [personas/users/](personas/users/README.md) | ユーザーペルソナ：7社・28名、会社ごとのフォルダ |
| [personas/others/](personas/others/README.md) | その他のペルソナ：外部の役割・ユーザー以外11名 |
| [docs/scenario-library.md](docs/scenario-library.md) | シナリオ詳細：手順・合格条件・証拠・失敗の見分け方（再利用用） |
| [docs/scoring-rubric.md](docs/scoring-rubric.md) | 採点ルーブリック：観点毎0〜5点、重み付き総合点とA〜E評価、ゲート条件 |
| [feedback/template.md](feedback/template.md) | フィードバック記録のひな形 |
| `feedback/` | 実施したフィードバックの記録（日付ごと） |

## ペルソナの範囲

| 会社 | 業種 | 規模 | 主な勤務形態 |
|---|---|---|---|
| [あおば精密工業](personas/users/aoba-seimitsu/README.md) | 製造業 | 86名 | 工場シフト・交替制、パート |
| [ネクストリンク](personas/users/nextlink/README.md) | IT・SaaS | 48名 | フレックス、リモート、裁量労働 |
| [まちかどフーズ](personas/users/machikado-foods/README.md) | 飲食・小売（多店舗） | 340名 | 店舗シフト、アルバイト、深夜 |
| [さくらケアグループ](personas/users/sakura-care/README.md) | 介護・医療 | 185名 | 夜勤、変形労働、非常勤 |
| [みらい物流建設](personas/users/mirai-logistics/README.md) | 運送・建設 | 150名 | 現場直行、運転業務、日給月給 |
| [税理士法人ひかり](personas/users/hikari-tax/README.md) | 士業・専門サービス | 24名 | 通常勤務、繁忙期残業、兼任総務 |
| [グローバル商事ビジネスサービス](personas/users/global-shoji-bs/README.md) | 大企業の子会社 | 920名 | 多拠点、労働組合、監査対応 |

会社名・氏名はすべて架空です。実在の会社・個人とは関係ありません。

## 運用の約束

- ペルソナの追加・変更・フィードバック記録は Muse 側で行い、このリポジトリに残します
- フィードバックを外部（Slack など）へ出すときは、出す前にオーナーの確認を取ります
- 試用では架空のデータだけを使い、実在の個人情報は入れません
- 画面や紹介ページから分かることだけで評価し、リポジトリの中身を見たレビューとは混ぜません
