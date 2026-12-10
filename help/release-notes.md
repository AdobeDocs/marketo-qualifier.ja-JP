---
title: '[!DNL Adobe Marketo Qualifier] リリースノート'
description: '[!DNL Adobe Marketo Qualifier]の新機能について説明します。'
feature: Agentic AI, Sales Insights, Account Journeys
role: User
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '1228'
ht-degree: 8%
---
# [!DNL Adobe Marketo Qualifier] リリースノート

## 今後のリリース

これらの更新の公開日を決定する必要があります。

* 修正されたコピー、AIにより記述されたセクション、またはその両方を使用して、新しいエディターでタッチポイントメールを作成します。 CRMとMarketoのトークンとフォールバックテキストを使用してオブジェクトやボディをパーソナライズし、予約リンクを挿入し、見込み客を追加する前にメールをプレビューします。 [詳細情報](outbound-workflows.md#step-3-generate-and-review-touchpoints)。
* 新しくデザインされたレビューの顧客接点ページで下書きを確認できます。 どの見込み客がすべてのチェックに合格したか、レビュー用にフラグ付けされたか、生成できなかったかを確認し、5つの品質チェックのスコアを比較します。 特定のフィードバックを使用して、ドラフトを修正する、ドラフトが書面どおりに適している場合はレビューをスキップする、選択した見込み顧客にドラフトを書き換える、といった操作が可能です。 [詳細情報](outbound-workflows.md#review-and-refine-generated-emails)。
* アウトバウンドワークフローとアウトバウンドパフォーマンスの「概要」タブは、独自の結果で開き、同じフィルターと期間に対して、同じアクティブな見込み顧客とミーティングの予約済み数を表示します。 フィルターをクリアすると、組織全体が表示されます。 アウトバウンドパフォーマンスのCampaigns テーブルを任意の列で並べ替えます。 [詳細情報](performance.md#overview-tab)。

## 2026年11月リリース

* リードのリストに各リードのリンクされた取引先責任者の詳細を表示し、取引先責任者とアカウントのフィールドでリードをフィルタリングし、取引先責任者とアカウントのトークンを使用してリードにメールをパーソナライズします。 [詳細情報](prospects.md#show-contact-details-in-the-leads-list)。
* 見込み客をアウトバウンドワークフローに追加したり、メールを承認したりするときは、見込み客を一括で選択します。 見込み客を追加する際に、Shift キーを押しながらクリックして範囲を選択します。 [詳細情報](outbound-workflows.md#step-5-add-prospects-and-start-email-generation)。
* 予約されたミーティング、LinkedInのメール、アウトバウンドワークフローからの電話が[!DNL Marketo Engage]のアクティビティとして表示されるようになりました。マーケターは、スマートリスト、トリガー、レポートでそれらを使用できます。 [詳細情報](integrations.md#configure-activity-sync-outbound-mapping)。
* カスタムフィールドや業界などの組織の選択リスト値など、独自のCRM アカウントフィールドを使用して、スマートオーディエンス（Beta）アカウントを説明します。 [詳細情報](smart-audience.md#describe-and-preview-accounts)。
* アウトバウンドパフォーマンスの「メール」タブでチームメンバーを検索して、担当者のメール結果をすばやく見つけることができます。 [詳細情報](performance.md#emails-tab)。
* 見込み客は[!DNL Adobe Marketo Qualifier]で自分の予約ページでミーティングを予約し、OutlookまたはGoogleのカレンダーの開封時間がタイムゾーンで表示されるようになりました。 予約リンクがアウトリーチメールに追加され、転送されたメールからの予約を含むあらゆる予約がカウントされ、予約されたミーティングが1か所に一覧表示されます。 [詳細情報](outbound-workflows.md#meeting-booking)。
* 所有者、作成者、キャンペーン、親アカウントなど、別のレコードにリンクするCRM フィールドは、見込み客リスト、見込み客ページ、メールのパーソナライゼーションにレコードの名前を表示するようになりました。 管理者は、リンクされたフィールドと数値フィールドをフィルタリング可能にすることができるため、担当者は見込み客を名前でフィルタリングしたり、アカウントのリンクされたレコードで連絡先をフィルタリングしたり、「いいえ」などの数値でフィルタリングしたりできます。 従業員の。 [詳細情報](prospects.md#filter-and-find-prospects)。
* WebhookまたはAPI資格情報を設定せずに、任意のトリガーまたはバッチ Smart Campaignに&#x200B;**[!UICONTROL Send to Marketo Qualifier]** フローステップを追加して、[!DNL Marketo Engage]から[!DNL Marketo Qualifier]にリードを送信します。 アウトバウンドワークフローに一致するリードは、レビューのためにオーナーに推奨されます。 [詳細情報](marketing-highlights-setup.md)。
* 誰にリーチしたいのかを分かりやすい言葉で説明して、CRMのリードと取引先責任者のフィルターを作成し、あらゆるリードと取引先責任者のフィルターをアウトバウンドワークフローのターゲティングに使用し、一致する見込み客を保存する前にプレビューします。 [詳細情報](outbound-workflows.md#step-2-configure-targeting-filters)。
* 役職や電子メールなどのテキストフィールドで、1つのフィルターにつき最大5つの値を使用して、見込み客を一度に複数の値でフィルタリングします。 [詳細情報](prospects.md#filter-and-find-prospects)。
* AIによるドラフトの返信をレビュー、編集、送信して、アウトバウンドワークフローから見込み客の返信に直接送ったり、適合しないドラフトを却下したりできます。 [詳細情報](outbound-workflows.md#review-and-send-ai-draft-replies)。
* SalesforceまたはMicrosoft Dynamics 365に[!DNL Adobe Marketo Qualifier]をインストールし、SalesforceのリストビューとレコードページからアウトバウンドワークフローまたはMarketo キャンペーンに見込み顧客を追加します。 [詳細情報](crm-plugin-setup.md)。
* スマートオーディエンス（Beta）を活用してより迅速に始めましょう。ガイド付きのチュートリアル、オーディエンス作成時のクイックアドオン、記録数を含むより明確なリスト、表示されたままのアカウント列、色分けされたスコア。 [詳細情報](smart-audience.md)。
* スマートオーディエンス（Beta）で適切なアカウントとリードを見つけ、優先順位を付けましょう。 必要なアカウントを平易な言葉で説明し、CRM データと成長シグナルを追加し、スコアリングリードを確認し、アウトバウンドワークフローに追加します。 [詳細情報](smart-audience.md)。
* アカウントフィールドと連絡先フィールドおよび商談フィールドで連絡先をフィルタリングし、適切な連絡先を見つけ、アウトバウンドワークフローをより正確にターゲティングできます。 [詳細情報](prospects.md#filter-and-find-prospects)。
* コンタクトには関連するアカウントとオーナーの名前が表示され、見込み客のページにはマーケティング活動の90日間が表示され、30日間から増加しました。 [詳細情報](prospects.md#review-prospect-details)。

## 10-08-2026

このリリースには次のものが含まれます。

* アウトバウンドワークフローを再利用するか、実行中のワークフローのタッチポイントを変更し、それを複製してコピーを編集します。 コピーは、見込み客のいないプライベートドラフトとして開始され、元のワークフローは変更されません。 [詳細情報](outbound-workflows.md#duplicate-an-outbound-workflow)。
* 目標、ターゲティング、タッチポイント、設定の間を移動できるコンパクトなレイアウトでアウトバウンドワークフローを設定できます。 [詳細情報](outbound-workflows.md#create-an-outbound-workflow)。
* メール返信時に明確なオプトアウトリクエストが自動的に認識されます。 見込み客はオプトアウトとマークされ、それ以上の顧客接点は送信されません。 [詳細情報](outbound-workflows.md#opt-out-requests-in-replies)。
* web調査と製品固有の顧客ケーススタディを、関連性と識別されたソースごとにランク付けしたトークポイントと組み合わせた、単一のブリーフでミーティングに備えることができます。 [詳細情報](prospects.md#generate-meeting-prep)。
* 生成された電子メールは、品質ガイドラインと比較してチェックされ、必要に応じて書き換えられてレビューされます。 各メールは送信前にレビュー、編集、承認することになります。 [詳細情報](outbound-workflows.md#review-and-refine-generated-emails)。

## 09-22-2026

このリリースには次のものが含まれます。

* 組み込みのCRM プラグインで[!DNL Marketo Sales Insights]とエージェント型データを表示し、見込み客を[!DNL Marketo Qualifier]に追加します。 [詳細情報](admin-settings.md#crm-mcp-and-the-embedded-plugin)。
* ベストベット、マイウォッチリスト、web アクティビティ、メールエンゲージメント、ウェビナーアクティビティにより、CRM リードに優先順位を付けることができます。 [詳細情報](admin-settings.md#prioritize-leads-in-the-crm-plugin)。
* [!DNL Marketo] アクティビティがアウトバウンドワークフローのターゲティング条件に一致する見込み顧客に対するレコメンデーションを取得します。 オーナーは、登録とアウトリーチの前に見込み客をレビューし、承認します。 [詳細情報](outbound-workflows.md#automatically-enroll-prospects-from-marketing-highlights)。
* 見込み客のコンテキストを確認し、見込み客リストを書き出して、[!DNL Marketo Optimizer]件のPrimeおよびUltimate インスタンスでAI担当者の概要を表示します。 [詳細情報](prospects.md#review-prospect-context-and-export-the-list)。
* 生成された見込み客のメールをタスクキューから確認して承認し、アウトバウンドワークフロー中にエージェントの提案を返します。 [詳細情報](tasks.md)。

## 09-08-2026

このリリースには次のものが含まれます。

* プロファイル設定で独自のメール作成スタイルを一度設定すれば、生成されるあらゆるメールがそのスタイルに従います。 [詳細情報](profile-settings.md#email-drafting-context)。
* 新しい「ミーティング調査」タブで、見込み客のページから目標ベースまたはカスタムのミーティング準備を生成します。 [詳細情報](prospects.md#generate-meeting-prep)。
* 管理者は、アウトバウンドワークフローをチームメイトに割り当て、ワークフロー設定をデフォルトにリセットできます。 [詳細情報](outbound-workflows.md#create-an-outbound-workflow)。
* CSVから見込み客をインポートする際にカスタムフィールドをマッピングし、生成されたメールでそれらの値を使用します。 [詳細情報](prospects.md#build-your-prospect-list)。
* 生成されたメールは、インポートした追加の見込み客データを使用し、見込み客の言語でネイティブに作成できます。 [詳細情報](outbound-workflows.md#step-5-add-prospects-and-start-email-generation)。
* アウトバウンドパフォーマンスでは、デフォルトで開封率とクリック率が表示され、未加工の数と組織レベルでの見込客数の切り替えが表示されます。 [詳細情報](performance.md)。
* CRM同期ルールは、見込み客がアウトバウンドワークフローを通過すると、CRM ステータスを自動的に更新します。 [詳細情報](admin-settings.md#configure-crm-sync-rules)。
* [!DNL Marketo Qualifier]、CRM、[!DNL Marketo]、[!DNL Marketo Optimizer]のデータでAI チャットの質問を行います。 [詳細情報](ai-assistant.md#ask-ai-chat-across-your-connected-data)。

## 08-17-2026

[!DNL Marketo Qualifier]はスタンドアロンアプリとして利用できるようになりました。 [!DNL Marketo Engage]と[!DNL Marketo Optimizer]をサポートしています。

このリリースには次のものが含まれます。

* AIが生成したアクティビティの概要とシグナルベースのスコアリングによる、見込み顧客とアカウントの優先順位付け。 [見込み顧客に関する詳細](prospects.md#review-prospect-details)または[&#x200B; アカウント &#x200B;](accounts.md#account-insights)を確認します。
* AIが提案したケイデンスとドラフト付きメールによる、目標主導のアウトバウンドワークフロー。 [詳細情報](outbound-workflows.md)。
* 電話、LinkedInMails、メールレビュー用の統合タスクキュー。 [詳細情報](tasks.md)。
* カレンダー統合によるミーティングの自動予約。 [詳細情報](outbound-workflows.md#meeting-booking)。
* 自社のプレイブック資料でAIのアウトリーチを支援するためのナレッジセンター。 [詳細情報](admin-settings.md#knowledge-center)。
* CRM、エンゲージメント、ナレッジセンターのデータにもとづいて、自然言語での質問に対応するAI チャット。 [詳細情報](ai-assistant.md)。
* 電子メールおよびミーティング予約のパフォーマンスレポート： [詳細情報](performance.md)。
* CRMまたはOutlook内でアクセスするためのブラウザーと電子メールのプラグイン。 [詳細情報](admin-settings.md#crm-mcp-and-the-embedded-plugin)。
* SalesforceとMicrosoft Dynamics 365の統合のサポート。 [詳細情報](integrations.md)。
