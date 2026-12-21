---
title: ユーザーとユーザーの詳細の表示
description: CX Enterpriseの管理ツールについて説明します。 すべてのCX Enterprise ユーザーとポリシーの並べ替え可能でフィルタリング可能なリストを表示します。
index: true
feature: Admin Console
topic: Administration
role: Admin
level: Experienced
exl-id: 127eecdd-3862-48ba-8cf6-a8082d2b7bae
autotag-review: '2026-05-12T21:20:07.920Z'
TQID: 'https://experienceleague.adobe.com/UF7Yw3I7-TeV5zCGajQwMDyc57ousR8aRomOigntA68'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: f7bdf6be-dd3b-4d2d-ac52-0e62ed0d3102
    internal-label: Admin Console
feature_v2:
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: eb7e29b9-c5e9-4ed0-8e4b-6465dabb3cb1
    internal-label: Admin tools
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fd34ce3c983478c3efe2358b6fc90b30574936ce
workflow-type: tm+mt
source-wordcount: '945'
ht-degree: 11%
---
# CX Enterprise ユーザーとポリシーの表示 {#view-cx-enterprise-users-and-policies}

[!UICONTROL 管理ツール &#x200B;]は、CX Enterprise組織内のユーザーと製品プロファイルの並べ替え可能でフィルタリング可能なビューを提供します。 このツールを使用して、ユーザーのアクセス権、管理者の役割、サインインアクティビティを確認したり、製品プロファイルに関連付けられているユーザー、グループ、開発者、統合、管理者を調べたりします。

## 始める前に {#before-you-begin}

CX Enterpriseへの管理アクセス権が必要です。

## 管理ツールへのアクセス {#access-the-admin-tool}

1. [Adobe Experience Cloud](https://experience.adobe.com/)にログインします。

   ![管理ツールへのアクセス &#x200B;](../assets/admin-tool.png)

1. **[!UICONTROL クイックアクセス]**&#x200B;で、**[!UICONTROL 管理ツール]**&#x200B;を選択します。

   または、`home`をExperience Cloud URLの`admin`に置き換えます。

[!UICONTROL &#x200B; ユーザー] ページが開きます。

## ユーザーの表示とフィルター {#view-and-filter-users}

[!UICONTROL Users] ページには、組織内のCX Enterpriseにアクセスできるユーザーが表示されます。 このページを使用して、アプリケーションの使用権限と最近のサインインアクティビティを確認します。

![管理ツール ユーザーページ &#x200B;](../assets/admin-tool-users.png)

| 要素 | 説明 |
| --- | --- |
| [!UICONTROL 名前] | ユーザーの姓と名。 Select詳細を表示するには、ユーザー名を指定します。 |
| [!UICONTROL メール] | ユーザーのアカウントに関連付けられているメールアドレス。 |
| [!UICONTROL ID タイプ] | ユーザのアカウントの ID タイプです。 詳しくは、「[Adobe Admin ConsoleのIDの種類](https://helpx.adobe.com/jp/business/enterprise/identity-sso/set-up-identity/identity-types.html)」を参照してください。 |
| [!UICONTROL ソリューション] | CX Enterpriseのアプリケーションにアクセスできます。 |
| [!UICONTROL 最終ログイン &#x200B;] | ユーザーがCX Enterpriseにログインした最新の日時。 |

ユーザーリストをカスタマイズするには：

* 名前または電子メールでユーザーを検索します。 検索テキストは、入力したテキストと一致します。
* [!UICONTROL 名前]、[!UICONTROL 電子メール &#x200B;]、または[!UICONTROL 最終ログイン &#x200B;]を昇順または降順で並べ替えます。
* Select **[!UICONTROL 複数のフィルターを適用するには]**&#x200B;でフィルターを実行します。

複数のフィルターカテゴリを適用する場合、ビューはそれらをAND ロジックと組み合わせます。 同じカテゴリ内の複数の値は、OR ロジックを使用します。

| 要素 | 説明 |
| --- | --- |
| [!UICONTROL 電子メールドメイン &#x200B;] | 電子メールアドレス内の1つ以上の文字列でフィルタリングします。 各検索語句の後にEnter キーを押して、別の値を追加します。 |
| [!UICONTROL ID タイプ] | 1つ以上のID タイプでフィルタリングします。 |
| [!UICONTROL ソリューション] | 1つ以上のアプリケーションでフィルタリングします。 |

## ユーザの詳細の表示 {#view-user-details}

1. [!UICONTROL &#x200B; ユーザー] ページで、ユーザーの電子メールアドレスを選択します。

   ![管理ツールでユーザーの詳細を表示](../assets/admin-tool-user-details.png)

詳細ビューには、ユーザーのアプリケーションアクセス、管理および製品の役割、ログイン情報が表示されます。

### 概要 {#about-user}

**About** セクションは、ユーザーアカウントを次のように要約します。

* ユーザーアバターおよびシステム管理者バッジ（該当する場合）
* 名前
* メール
* ユーザー名。 Federated ID アカウントでは、電子メールアドレスとは異なるユーザー名を使用できます。
* [ID タイプ](https://helpx.adobe.com/jp/business/enterprise/identity-sso/set-up-identity/identity-types.html)
* 国
* 最終ログイン

### ソリューション概要 {#solutions-summary}

「**ソリューション**」セクションでは、該当する場合は製品管理ロールを含め、ユーザーがアクセスできるCX Enterprise アプリケーションの概要を示します。

### 製品アクセス {#product-access}

**詳細製品アクセスリスト**&#x200B;には、ユーザーに割り当てられたすべての製品プロファイルが表示されます。

| 要素 | 説明 |
| --- | --- |
| [!UICONTROL 製品] | 製品プロファイルに関連付けられている製品です。 |
| [!UICONTROL &#x200B; インスタンス &#x200B;] | 製品および製品プロファイルに関連付けられた、テナントまたはログイン会社などのインスタンス。 |
| [!UICONTROL 製品プロファイル &#x200B;] | 製品プロファイルの一意の名前。 |
| [!UICONTROL &#x200B; グループで割り当て] | ユーザーを製品プロファイルに関連付けるユーザーグループ。 空白の値は、製品プロファイルが直接割り当てられたことを意味します。 |
| [!UICONTROL 製品の役割] | 製品プロファイルにおけるユーザーの役割。 現在、この情報は Adobe Target 製品プロファイルにのみ適用されます。 |

## ポリシーの表示とフィルター {#view-and-filter-policies}

[!UICONTROL Policies] ページは、製品プロファイルページとも呼ばれ、組織内のCX Enterprise製品プロファイルを表示します。 このページを使用して、製品、インスタンス、ユーザー、開発者およびプロファイルの詳細を確認します。

管理ツールの![&#x200B; ポリシーページ &#x200B;](../assets/admin-tool-policies.png)

| 要素 | 説明 |
| --- | --- |
| [!UICONTROL 製品プロファイル &#x200B;] | 製品プロファイルの名前です。 |
| [!UICONTROL 製品] | 製品プロファイルに関連付けられている製品です。 |
| [!UICONTROL &#x200B; インスタンス &#x200B;] | 製品プロファイルに関連付けられているテナントまたはログイン会社。 ダッシュ（ – ）は、製品が一意のインスタンスまたはテナントを使用していないことを示します。 |
| [!UICONTROL &#x200B; ユーザー数] | 直接割り当てまたはグループ割り当てによって製品プロファイルに関連付けられた一意のユーザーの数。 |
| [!UICONTROL 開発者の数] | 製品プロファイルに関連付けられている開発者の数。 |

ポリシーリストをカスタマイズするには：

* 製品プロファイルを名前で検索します。
* [!UICONTROL 製品プロファイル &#x200B;]、[!UICONTROL 製品]、[!UICONTROL &#x200B; インスタンス &#x200B;]、[!UICONTROL &#x200B; ユーザー数]、または[!UICONTROL 開発者の数]を昇順または降順で並べ替えます。
* Select **[!UICONTROL フィルター条件]**：インスタンスまたはソリューションにフィルターを適用します。

| 要素 | 説明 |
| --- | --- |
| [!UICONTROL &#x200B; インスタンス &#x200B;] | インスタンス列内の1つ以上の文字文字列でフィルタリングします。 各検索語句の後にEnter キーを押して、別の値を追加します。 |
| [!UICONTROL ソリューション] | 1つ以上のアプリケーションでフィルタリングします。 |

## ポリシーの詳細を表示 {#view-policy-details}

1. [!UICONTROL &#x200B; ポリシー] ページで、製品プロファイル名を選択します。

   ![管理ツールでポリシーの詳細を表示](../assets/admin-tool-policy-detail.png)

詳細ビューには、製品プロファイルに関連付けられたユーザー、グループ、開発者、統合、管理者、権限、リソースが表示されます。

製品プロファイルの詳細をCSV ファイルとして書き出すことができます。

* **件名の詳細**：ユーザー、ユーザーグループ、開発者、統合、管理者
* **権限とリソース**：製品プロファイルに含まれる権限とリソース

### 概要 {#policy-summary}

**概要** セクションには次の内容が表示されます。

* 製品プロファイル名
* ユーザ数
* デベロッパー数
* 統合数
* 関連付けられている製品
* インスタンス

### 被写体 {#detailed-subject-list}

**詳細な件名リスト**&#x200B;には、製品プロファイルに割り当てられたすべてのユーザー、ユーザーグループ、開発者、統合、管理者が表示されます。

| タブ | 説明 |
| --- | --- |
| [!UICONTROL ユーザー] | 製品プロファイルに含まれるユーザー。 「[!UICONTROL &#x200B; グループで割り当て済み]」列には、グループベースの割り当てが表示されます。 |
| [!UICONTROL &#x200B; ユーザーグループ &#x200B;] | 製品プロファイルに関連付けられたユーザーグループ。 |
| [!UICONTROL 開発者] | 製品プロファイルに関連付けられた開発者。 |
| [!UICONTROL 統合] | 製品プロファイルに関連付けられた統合。 |
| [!UICONTROL 管理者] | 製品プロファイルに関連付けられた管理者。 |

### 権限とリソース {#permissions-and-resources}

**詳細な権限とリソース リスト**&#x200B;には、製品プロファイルで使用できる権限とリソースが表示されます。 チェックマーク （✔）は、項目が含まれていることを示します。

タブと列では、製品プロファイルに適用される製品とリソースのカテゴリに従ってアイテムがグループ化されます。

## このトピックに関するその他のヘルプ {#more-help}

* [Adobe Admin Consoleでのユーザーの管理](https://helpx.adobe.com/jp/business/enterprise/users/understand-user-management/user-management-overview.html)
