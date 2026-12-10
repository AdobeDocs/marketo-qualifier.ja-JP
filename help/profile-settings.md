---
title: プロファイル設定を指定
description: Adobe Marketo Qualifier プロファイル設定でメール接続、署名、カレンダーの利用可能設定を行う方法について説明します。
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/YsrBduYA7jKhgxttexqMBBpgDIq23s6wUb4Wp6y6h3g'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8c781b4-253f-436e-b9f1-a71172814e41
    internal-label: Profile Settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '475'
ht-degree: 2%
---

# プロファイル設定

左側のナビゲーションで、**[!UICONTROL 設定]**&#x200B;を展開し、**[!UICONTROL プロファイル設定]**&#x200B;を選択します。 これらの設定を使用して、個人情報、メール接続、カレンダー、チャットの空き状況を管理します。

![電子メール接続と署名設定を含むプロファイル設定ランディングページ &#x200B;](assets/profile-settings-default.png){width="800" zoomable="yes"}

## メールの設定

「**[!UICONTROL メール設定]**」タブで、メール接続を設定します。

* **[!UICONTROL メール接続]** — Microsoft OutlookまたはGoogleを選択し、サインインプロセスに従います。 必要に応じて、承認するアクセスと管理者の承認パスについては、[Connect Outlook](integrations.md#connect-outlook)を参照してください。
* **[!UICONTROL 電子メール署名]** – 生成された電子メールで使用される署名を追加または更新します。

### メール作成コンテキスト

![&#x200B; メールのコンテキスト &#x200B;](assets/profile-email-instructions.png)

電子メールのトーン、構造、スタイルを一貫して設定するには、「プロファイル設定」の「**[!UICONTROL 電子メールの手順]**」タブを開きます。 アウトバウンドワークフローのタッチポイントシーケンスの上にある「**[!UICONTROL 書き方をカスタマイズ]**」を選択して、プロファイル設定にアクセスすることもできます。

「**[!UICONTROL メールの手順]**」エリアにプレーンマークダウンでコンテキストを書きます。
これを使用して、次の項目を定義します。

* トーンとボイス
* 構造と長さ
* Personalizationと挨拶のルール
* 件名のスタイル
* エンゲージメントシグナルの使用方法
* 指標、プルーフポイント、カスタマーストーリーのフレーム化

デフォルトでは、ドラフトはハウススタイルのコンテキストを使用するため、既存のドラフトは独自のコンテキストを追加するまで変更されません。

## カレンダー設定

カレンダーを接続すると、個人予約ページと予約リンクが[!DNL Adobe Marketo Qualifier]に設定されます。 見込み客は自分のタイムゾーンで開封時間を確認します。 Marketo Qualifierでは、アウトリーチメールに予約リンクが追加されるため、スケジュール URLを作成したり貼り付けたりする必要はありません。

「**[!UICONTROL カレンダー設定]**」タブで、カレンダーを接続し、ミーティング設定を設定します。

* **[!UICONTROL カレンダー接続]** – 「**[!UICONTROL Outlookに接続]**」または「**[!UICONTROL Googleに接続]**」を選択し、サインインプロセスに従います。
* **[!UICONTROL ミーティング確認メール]** – 見込客がミーティングを予約した後に受信する確認メールの件名と本文を定義します。 会議にTeams リンクを追加するには、**[!UICONTROL Microsoft Teams会議リンクを含める]**&#x200B;を選択します。
* **[!UICONTROL 環境設定]** - デフォルトのミーティングの長さとミーティング間のバッファーを設定します。

開封時間は、[&#x200B; カレンダーの空き状況](#calendar-availability)の設定に従います。 見込み客の予約エクスペリエンスと予約の記録方法については、[&#x200B; ミーティング予約](outbound-workflows.md#meeting-booking)を参照してください。

カレンダーの接続を解除した場合：

* アクティブな予約リンクが機能しなくなります。
* 予約ページに、一時的な利用不可メッセージが表示されます。
* 設定は、再接続したときに保持されます。

## カレンダーの可用性

Adobe Marketo Qualifierのカレンダーの空き状況は、次の2つの入力に基づいています。

* 接続されているOutlookまたはGoogle カレンダー
* **[!UICONTROL カレンダーの可用性]**&#x200B;の可用性とタイムスロットのルール

Marketo Qualifierは、接続されたカレンダーから、イベントの詳細ではなく、空き時間情報ステータスを読み取ります。 このステータスとルールを組み合わせることで、見込み客が予約できる時間枠を決定します。

次の項目を設定できます。

* 曜日ごとの作業時間
* 1日に複数のブロック（例：午前9:00 – 正午、午後1:00-5:00）
* 自分のタイムゾーン
* ミーティング期間
* ミーティングの前後のバッファー
* 最低限知らせ
* 予約ウィンドウ

>[!MORELIKETHIS]
>
>* [&#x200B; アウトバウンドワークフロー](outbound-workflows.md)
>* [統合](integrations.md)
>* [タスク](tasks.md)
