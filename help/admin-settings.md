---
title: 管理者設定
description: CRM フィールド、アクティビティの同期、電子メールのオプトアウト、およびその他[!DNL Adobe Marketo Qualifier]の管理設定を管理する方法について説明します。
feature: Agentic AI, Sales Insights, Account Journeys
role: Admin
internal-label: Administration
autotag-review: '2026-10-08T17:58:28.029Z'
TQID: 'https://experienceleague.adobe.com/2eccZWj1XY7qP20n6GcnBe6PZwNkp0ALhZfOhljwZF8'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
  - id: ace0d1fc-8e69-4e6a-a442-37fc40985eea
    internal-label: Account Qualification Agent
subfeature_v2:
  - id: bdb3c167-3513-52b9-948f-cab8397ca360
    internal-label: Knowledge center
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d869dc2cd17714a4ce23c39c625cb70dbbe00036
workflow-type: tm+mt
source-wordcount: '1565'
ht-degree: 0%
---

# 管理者設定

**[!UICONTROL 管理者設定]**&#x200B;を使用して、CRM統合の設定、ナレッジセンターの管理、メールのオプトアウトの設定を行います。

管理ページを開くには、左側のナビゲーションで&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 管理者設定]**&#x200B;を選択します。

![接続されたSalesforce CRMとフィールドマッピングを示す管理者設定ランディングページ &#x200B;](assets/admin-settings-default.png){width="800" zoomable="yes"}

[!DNL Adobe Marketo Qualifier] SalesforceまたはMicrosoft Dynamics 365に接続します。 この連携により、Account Qualification Agent（AQA）では、リード、アカウント、取引先責任者、アクティビティ、所有者を一貫して把握できます。 また、Marketo Qualifierでは、アウトリーチアクティビティとオプトアウトステータスをCRMに書き込み、アウトリーチアクティビティをMarketoに同期することもできます。

CRM接続、フィールドマッピング、およびアクティビティの同期を設定するには、**[!UICONTROL 管理]** > **[!UICONTROL 管理者設定]** > **[!UICONTROL CRM接続]**&#x200B;に移動します。 標準ユーザーは、設定されたCRM データとフィルターを使用できますが、これらの設定を変更することはできません。 CRMを初めて接続する場合は、[開始](getting-started.md#connect-your-crm)を参照してください。

>[!IMPORTANT]
>
>**[!UICONTROL 管理者設定]**&#x200B;にアクセスするには、`Marketo Qualifier`と`Marketo Qualifier Admins` ユーザーグループの両方のメンバーシップが必要です。

## CRM MCPと組み込みプラグイン

Marketo QualifierとCRMの連携には、次のような利点があります。

* **CRM MCP クエリ** - Account Qualification Agentはライブ CRM データをクエリし、回答とインサイトがレコードの現在の状態を反映するようにします。
* **埋め込みプラグイン** - CRM プラグインは、CRM内の[!DNL Marketo Sales Insights] （MSI）インサイトとエージェント型データを表示します。 プラグインを使用して、見込み客を[!DNL Marketo Qualifier]に追加します。 インストールとSalesforce アクションの設定については、[CRM プラグインの設定](crm-plugin-setup.md)を参照してください。
* **アクティビティの同期** – 管理者が&#x200B;**[!UICONTROL アクティビティの同期]**&#x200B;を有効にすると、アウトリーチアクティビティがCRMとMarketoに同期されます。

### CRM プラグインでリードに優先順位をつけます

CRM プラグインは、担当者がCRMから離れることなくリードに優先順位を付けることができる、デフォルトのホームを提供します。 利用可能なタブは、ソースとインテントごとに作業を整理します。

* **[!UICONTROL おすすめ]** - アクションの準備が整ったリード レコメンデーション。
* **[!UICONTROL マイウォッチリスト]** – 追跡しているリード。
* **[!UICONTROL Web アクティビティ]** – 既知のリードからの最近のサイト訪問。
* **[!UICONTROL 匿名のWeb アクティビティ]** – 未特定の訪問者からの訪問。
* **[!UICONTROL マイメール]** - リードに関連付けられたメールエンゲージメント。
* **[!UICONTROL ウェビナー]** - ウェビナーの登録と出席アクティビティ。

各リードには、[!DNL Marketo]件の電子メールのプレビュー、リードの詳細へのリンク、LinkedInの調査を含めることができます。 アクセスできるタブとデータは、CRM プラグイン設定によって異なります。

## CRM アクセス範囲

Marketo Qualifierは、CRMからユーザー、取引先責任者、オーナーのマッピング、リード、アカウント、商談、アクティビティを読み取ります。 ログに記録されたアウトリーチアクティビティとオプトアウトステータスのみがCRMに書き込まれ、アウトリーチアクティビティがMarketoに同期されます。 CRM管理者は、SalesforceまたはDynamicsでAPI アクセスを準備します。 次に、Marketo Qualifierの管理者が、CRMを接続し、インバウンドフィールドをマッピングして、アクティビティを同期するかどうかを選択します。

>[!NOTE]
>
>[基本を学ぶ](getting-started.md#connect-your-crm)の資格情報の手順では、CRM オブジェクトへの読み取りアクセスについて説明しています。 CRM設定に必要な対応する書き込みアクセス権を付与するには、アクティビティの同期をオンにするか、書き戻しをオプトアウトする場合は、CRM管理者と協力します。

## CRM フィールドのマッピング（インバウンドマッピング）

CRMが接続されたら、接続の&#x200B;**[!UICONTROL 管理]**&#x200B;を選択し、**[!UICONTROL インバウンドマッピング]**&#x200B;を開きます。 インバウンドマッピングでは、Marketo Qualifierがアプリケーションに取り込むCRM フィールドを制御します。

1. 「**[!UICONTROL セクションを追加]**」を選択します。
1. セクション名と説明を入力します。
1. エンティティタイプを選択します。 デフォルトでは、**[!UICONTROL 見込み客]**&#x200B;が選択されます。 **[!UICONTROL 連絡先]**、**[!UICONTROL アカウント]**、**[!UICONTROL 商談]**&#x200B;も利用できます。
1. CRM フィールドを読み込むには、フィールドを選択します。

   各フィールド行には、**[!UICONTROL 表示名]**、**[!UICONTROL フィールド名]**、**[!UICONTROL データタイプ]**&#x200B;が表示されます。

1. **[!UICONTROL 見込み客]** リストおよび[&#x200B; アウトバウンドワークフローターゲティング &#x200B;](outbound-workflows.md#step-2-configure-targeting-filters)でフィルターとして使用する見込み客、取引先責任者、アカウント、または商談の各フィールドに対して&#x200B;**[!UICONTROL フィルター可能]**&#x200B;を有効にします。

   サポートされているタイプには、別のCRM レコードにリンクするフィールド（所有者、キャンペーン、親アカウント）や、「いいえ」などの数値フィールドがあります。 従業員の。 フィールドは、データタイプがフィルタリングをサポートしている場合や、別のセクションで既に使用されている場合、フィルタリング可能です。

1. セクションをプレビューし、**[!UICONTROL 追加]**&#x200B;を選択します。

マッピングされたフィールドは、Marketo Qualifierの対応する領域に表示されます。

* 見込み客フィールドが&#x200B;**[!UICONTROL 人物]** タブに表示されます。
* マッピングされた連絡先フィールドは、**[!UICONTROL リード]** リストに列として表示できます。 フィルター可能な取引先責任者フィールドとアカウントフィールドは、**[!UICONTROL 取引先責任者]** リストと同じ設定を使用して、リードフィルターとしても使用できます。
* アカウントフィールドは、**[!UICONTROL アカウント]** タブに表示されます。 **[!UICONTROL アカウント]**&#x200B;のエンティティ タイプを持つセクションで、フィールドをフィルタリング可能にし、関係者が関連するアカウントの属性（業界、地域、アカウント タイプなど）で連絡先をフィルタリングできるようにします。
* 商談フィールドは、**[!UICONTROL アカウント商談]** セクションに表示されます。 フィルター可能な商談フィールドは、**[!UICONTROL My Opportunity Contacts]**&#x200B;に独自の列として表示され、**[!UICONTROL Stage （Opportunity）]**&#x200B;などのラベルが表示されて、連絡先フィールドと区別されます。

別のCRM レコードにリンクされているフィールドには、見込み客リスト、見込み客ページ、メールパーソナライゼーショントークンに、リンクされたレコードの名前が表示されます。

アカウントフィールドフィルタリングは、SalesforceおよびMicrosoft Dynamics 365で使用できます。 フィルター可能なアカウント、取引先責任者、商談のフィールドを組み合わせることで、連絡先を見つけ、アウトバウンドワークフローのターゲティング基準を定義することができます。

## アクティビティ同期の設定（アウトバウンドマッピング）

アクティビティ同期は、アウトバウンドワークフローから一致するユーザーに[!DNL Marketo Engage]でメールアクティビティとセールスフォローアップを書き込みます。 電子メールのエンゲージメントを追跡するだけでなく、担当者がそれらのタスクを完了すると、**[!UICONTROL セールスミーティングが予約された]**、**[!UICONTROL セールス LinkedIn アクティビティ]**、**[!UICONTROL セールス電話]**&#x200B;が記録されます。

アクティビティには、アウトバウンドワークフロー名、代表者、ミーティングまたはタスクの詳細が含まれます。 マーケターは、スマートリスト、キャンペーン、スコアリング、レポートで使用できます。 これらはバックグラウンドで自動的に記録され、北米、EMEA、オーストラリアで利用できます。 アクティビティの詳細とスマートリストの例については、[&#x200B; アクティビティ同期の設定](integrations.md#configure-activity-sync-outbound-mapping)を参照してください。

1. **[!UICONTROL CRM接続]**&#x200B;から、接続されたCRMの&#x200B;**[!UICONTROL 管理]**&#x200B;を選択します。
1. **[!UICONTROL アウトバウンドマッピング]**&#x200B;を開きます。
1. **[!UICONTROL アクティビティ同期]**&#x200B;をオンにして、Marketo Qualifier アウトリーチアクティビティをCRMとMarketoに同期します。

アクティビティの同期がオフの場合、Marketo Qualifierは引き続きインバウンド CRM データを使用しますが、アウトリーチアクティビティをCRMまたはMarketoに同期しません。

## CRM同期ルールの設定

Marketo Qualifierでは、見込み客がアウトバウンドワークフローを通過する際に、リードステータスがSalesforceおよびMicrosoft Dynamicsに自動的に更新されるため、担当者がCRMを手動で更新する必要はなくなります。

### CRM同期ルールの機能

更新は、リードだけでなく、**[!UICONTROL リード]**、**[!UICONTROL コンタクト]**、**[!UICONTROL アカウント]**、または&#x200B;**[!UICONTROL 商談]** レコードをターゲットにできます。

次のアウトバウンドワークフローのモーメントに対して更新が実行されます。

* ワークフローに追加された、返信された、またはミーティングが予約された
* 担当者またはワークフローによって削除されました。返信なし
* オプトアウトまたは電子メールのバウンス

フィールド値は動的なトークンでパーソナライズできるため、CRMの更新では、静的な値ではなく見込み客の実際のジャーニーを反映できます。 トークンには、代表者の名前、アウトバウンドワークフロー名、ミーティングの日時などの詳細が含まれます。

CRMと互換性のある値のみが書き込まれ、1つの失敗したフィールドが他のフィールドをブロックせず、一時的な問題が自動的に再試行されます。 すべての更新を追跡して、同期した項目と注意が必要な項目を確認できます。

### CRM同期ルールの設定

CRM同期ルールを設定するには、次の手順に従います。

1. 左側のナビゲーションで、**[!UICONTROL 管理]**&#x200B;を展開し、**[!UICONTROL 管理者設定]** > **[!UICONTROL CRM接続]**&#x200B;を選択します。
1. 接続されたCRMの&#x200B;**[!UICONTROL 管理]**&#x200B;を選択し、**[!UICONTROL 同期ルール]**&#x200B;を選択します。
1. ターゲット CRM エンティティとフィールドを選択し、上記のワークフローモーメントにマッピングして、切り替えをオンにします。

CRM同期ルールを設定すれば、セールス部門は、リード、取引先責任者、アカウント、商談の最新かつ正確なステータスを確認できるようになり、データの遅延や手作業を削減できます。

## ナレッジセンタープレイブックの作成 {#knowledge-center}

**[!UICONTROL ナレッジセンター]**&#x200B;では、Account Qualification Agent （AQA）が販売資料にアクセスできます。 Marketo Qualifierは、これらの学習リソースを利用して、調査、選定インサイト、自社の販売方法を反映したアウトリーチを生成します。 プレイブックを作成および管理できるのは管理者のみです。

![&#x200B; ナレッジセンター](assets/knowledge-center.png){width="800" zoomable="yes"}

1. 左側のナビゲーションで、**[!UICONTROL 管理]**&#x200B;を展開し、**[!UICONTROL 管理者設定]**&#x200B;を選択し、**[!UICONTROL ナレッジセンター]**&#x200B;を選択します。
1. Marketo Qualifierが会社を調査し、メールを作成するために使用する&#x200B;**[!UICONTROL 会社名]**&#x200B;および&#x200B;**[!UICONTROL 会社URL]**&#x200B;を設定します。
1. セールスプレイ、ICP （理想的な顧客像）、ポジショニングガイドなど、さまざまな営業資料を、PDF、PPTX、DOCX形式でアップロードできます。
1. 「**[!UICONTROL プレイブックを作成]**」を選択します。

このページには、最近作成されたプレイブックのステータスが表示され、コンテンツをアップロードした後に次に実行するアクションが表示されます。 ビルド後に最新のステータスを取得するには、**[!UICONTROL 更新]**&#x200B;を選択します。

アップロードされた各ドキュメントには、**[!UICONTROL Ready]**&#x200B;などの処理状態と、最終更新日も表示されます。

>[!NOTE]
>
>プレイブックの処理には最大で24時間かかる場合があります。

プレイブックの準備ができたら、担当者は次の2つの場所で使用できます。

* **送信メールプロンプト** - タッチポイントプロンプトで、ドキュメントに名前を付け、使用するコンテキストを記述します。 例えば、`Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`と入力します。 [&#x200B; タッチポイントの設定](outbound-workflows.md#step-3-generate-and-review-touchpoints)を参照してください。
* **AI チャット**：質問のナレッジセンターを参照してください。 例えば、`From the Knowledge Center, help me position the security solution for ABC Corp before tomorrow's call`と入力します。 [AI チャット &#x200B;](ai-assistant.md)を参照してください。

どちらの場合も、生成されたコンテンツは、一般的な調査ではなく、プレイブックのメッセージを反映します。

## グローバルメールオプトアウトの設定

1. 左側のナビゲーションで、**[!UICONTROL 管理]**&#x200B;を展開し、**[!UICONTROL 管理者設定]**&#x200B;を選択します。
1. 「**[!UICONTROL コンプライアンス]**」の下の「**[!UICONTROL メール設定]**」を選択します。
1. 登録解除フッターをアウトバウンドメールに追加するには、**[!UICONTROL すべてのメールにオプトアウトリンクを含める]**&#x200B;をオンにします。
1. **[!UICONTROL オプトアウトメッセージテンプレート]**&#x200B;に、フッターテキストを入力します。 登録解除リンクが表示される`{opt_out_link}` トークンを含めます。

設定は自動的に保存されます。

見込客がリンクを選択すると、Marketo Qualifierはその見込客への電子メールの送信を停止し、オプトアウトステータスを接続されたCRMに同期させます。 Marketo Qualifierは、見込み客のメール返信で、「メール配信を停止する」や「購読を解除する」などのオプトアウトリクエストを認識し、見込み客をオプトアウトとしてマークします。 同じ&#x200B;**[!UICONTROL オプトアウト]**&#x200B;のステータスとバッジが適用され、それ以上のタッチポイントは送信されません。 追加の設定は必要ありません。 「今すぐではない」など、明確に停止を求めない回答はオプトアウトとして扱われません。 返信[&#128279;](outbound-workflows.md#opt-out-requests-in-replies)の オプトアウト要求を参照してください。

## リファレンス：サンプル API パラメーター

CRM チームはこれらの例を使用して、読み取りアクセスが期待されるリードフィールドを返すことを確認できます。

### Dynamics ODataの例

```text
$select=fullname,_ownerid_value,leadid,emailaddress1,jobtitle,statuscode,createdon,modifiedon,statecode
$filter=_ownerid_value eq '<crmUserId>' [AND additional filters]
$expand=Lead_ActivityPointers(...),parentaccountid(...)
$orderby=modifiedon desc
```

### Salesforce SOQLの例

```sql
SELECT Id, Salutation, FirstName, LastName, Name, Title, Company, Email,
  LeadSource, Status, OwnerId, LastModifiedDate, LastActivityDate, CreatedDate,
  (SELECT Id, Subject, ActivityDate, Status FROM Tasks ORDER BY ActivityDate DESC LIMIT 1),
  (SELECT Id, Subject, ActivityDateTime FROM Events ORDER BY ActivityDateTime DESC LIMIT 1)
FROM Lead
WHERE OwnerId = '<crmUserId>' AND IsDeleted = false
ORDER BY LastModifiedDate DESC
```

>[!MORELIKETHIS]
>
>* [基本を学ぶ](getting-started.md)
>* [見込み客](prospects.md)
