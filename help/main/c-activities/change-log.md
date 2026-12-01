---
keywords: 활동 변경 로그;변경 로그
description: Adobe [!DNL Target]에서 활동의 변경 로그에 액세스하여 활동을 변경한 사람과 변경 사항이 발생한 시기에 대한 기록을 확인합니다.
title: 활동 변경 로그를 보려면 어떻게 해야 합니까?
feature: Activities
role: User, Developer
level: Beginner
exl-id: 72a901c1-4fba-4044-b72b-393cab56b936
TQID: 'https://experienceleague.adobe.com/YmadzVwbj4Hy1bk3Q7a0hp9oZ7-lSgl12ImQaEsiDwU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 10%
---
# 활동 변경 로그 {#change-log}

>[!BEGINSHADEBOX]

**이 페이지에서:** 활동에서 수행한 작업을 보는 방법, 수행한 사람 및 시기에 대해 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target] **[!UICONTROL 변경 로그]**&#x200B;는 변경 내용, 변경한 사람, 변경한 시간 등 활동에서 수행한 작업을 기록합니다. 활동의 명확한 내역을 제공하며 **[!UICONTROL 변경 로그]** 페이지가 실시간 인사이트에 대해 채워집니다.

**[!UICONTROL 로그 변경]** 페이지에 액세스하려면:

1. **[!UICONTROL 활동]**&#x200B;을 클릭한 다음 목록에서 활동을 클릭합니다.
1. 왼쪽 레일에서 **[!UICONTROL 로그 변경]**&#x200B;을 클릭합니다.

   페이지에는 활동이 생성, 업데이트, 활성화 또는 비활성화될 때마다 수행된 작업, 작업 날짜 및 작업을 수행한 사용자가 나열됩니다. 활동에서 사용된 사용자 지정 타겟 및 오퍼의 변경 사항도 나열됩니다.

   ![로그 메뉴 변경](assets/change_logs.png)

1. 작업을 오름차순 또는 내림차순으로 나열하려면 **[!UICONTROL 날짜]** 열 머리글을 클릭합니다.

1. 페이지를 새로 고침하여 상태 변경 사항을 확인합니다.

## Target 감사 로그 API

* [수정 버전: 마지막 작성자 이름 및 수정 후 타임스탬프로 감사 로그 가져오기](https://developer.adobe.com/target/administer/admin-api/#tag/Revisions){target=_blank}
* [목록 활동 변경 로그](https://developer.adobe.com/target/administer/admin-api/#tag/Activities/operation/getChangelog){target=_blank}
