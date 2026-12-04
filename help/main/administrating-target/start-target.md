---
keywords: 관리;승인자 역할;승인자
description: Adobe Target 관리자가 Adobe Experience Cloud에 대한 이메일 초대장을 받은 후 수행해야 하는 첫 번째 작업을 수행합니다.
title: 관리자의 첫 단계
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 4%
---
# 관리자의 첫 단계 {#start-target}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Experience Cloud] 초대를 받은 후 [!DNL Target] 관리자가 완료하는 첫 번째 작업을 알아봅니다.

>[!ENDSHADEBOX]

첫 번째 작업은 초대를 받고 초대를 수락하고 [!DNL Target] 계정을 연결한 다음 **[!UICONTROL 승인자]** 역할을 할당하는 것입니다. 이러한 작업 후 [사용자 관리](/help/main/administrating-target/c-user-management/c-user-management/user-management.md)에 설명된 대로 [!DNL Target Standard] 또는 [!DNL Target Premium]에 대한 사용자를 설정하십시오.

계정 기본값을 구성할 준비가 되면 [Target 관리 시작](/help/main/administrating-target/administrating-target.md)을 참조하십시오. UI에서 **[!UICONTROL 관리]**&#x200B;를 찾는 데 도움이 필요하면 [UI 이해 [!DNL Target] 를 참조하십시오](/help/main/c-intro/understand-the-target-ui.md).

## [!DNL Target]&#x200B;(으)로 초대 받기 {#get-invited}

[!DNL Adobe Admin Console]의 시스템 관리자는 [!DNL Target]에 사용자를 가입하도록 초대하여 관리자를 사용자로 추가해야 합니다. 시스템 관리자는 이들을 하나 이상의 역할별 제품 프로필(사용자 그룹)에도 추가해야 합니다. 두 작업은 모두 [Adobe Admin Console](https://adminconsole.adobe.com)에서 수행됩니다.

단계별 지침은 Adobe Enterprise 설명서의 [사용자 및 제품 프로필을 관리하는 방법 알아보기](https://helpx.adobe.com/kr/enterprise/using/users.html)를 참조하십시오.

시스템 관리자가 이러한 단계를 완료하면 초대 이메일이 전송됩니다.

## 초대 수락 {#accept-invitation}

[!DNL Adobe Experience Cloud] 가입 초대가 도착하면 동의하고 로그인하여 **[!UICONTROL 최종 사용자 사용권 계약]**(EULA)에 동의하십시오.

다음 단계를 사용하여 초대를 수락하고 [!DNL Target]을(를) [!DNL Experience Cloud] 계정에 연결합니다.

1. [!DNL Adobe Experience Cloud] 에 대한 초대를 수락합니다.
1. 메시지가 표시되면 아직 존재하지 않는 Adobe ID을 만들거나 기존 Adobe ID으로 로그인합니다.
1. **[!UICONTROL 사용 약관]**&#x200B;에 동의하십시오.
1. 지금까지 완료된 단계의 요약을 검토한 다음 **[!UICONTROL Experience Cloud로 계속]**&#x200B;을 클릭합니다.
1. [!DNL Adobe Experience Cloud]에 로그인하고 **[!UICONTROL 계정 연결]**&#x200B;을 클릭합니다.

   >[!NOTE]
   >
   >계정이 연결되어 있지 않으면 [!DNL Target]에 액세스할 수 없습니다.

   모든 **[!UICONTROL Experience Cloud]** 제품이 연결 페이지에 표시됩니다. **[!UICONTROL 대상 연결]**&#x200B;을 클릭한 다음 [!DNL Target] 사용자 이름과 암호를 입력합니다.
1. **[!UICONTROL Experience Cloud로 계속]**&#x200B;을 클릭합니다.

   이때 연결할 수 있는 권한이 있는 제품 프로필이 아직 없을 수 있습니다. 시스템 관리자가 [!DNL Adobe Admin Console]에 할당할 수 있습니다.
1. [!DNL Adobe Experience Cloud]을(를) 소개하는 비디오를 시청하십시오.
1. 권한을 새로 고치고 제품을 열려면 [!DNL Adobe Experience Cloud]에서 로그아웃한 다음 다시 로그인하십시오.

다음 작업은 [승인자 역할 할당](#assign-approver)입니다.

## 승인자 역할 지정 {#assign-approver}

초대를 수락하고 로그인한 후 [!DNL Target]이(가) [!DNL Experience Cloud] 계정에 표시되는지 확인한 다음 [!DNL Target]에 대해 **[!UICONTROL 승인자]** 역할을 지정하십시오.

지침은 조직의 라이선스에 따라 다릅니다.

* [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905) 라이선스에 대해서는 [역할 및 권한을 지정하는 방법 알아보기](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions)를 참조하세요.
* [Target Premium](/help/main/c-intro/intro.md#premium) 라이선스에 대해서는 [6단계: 역할 및 권한 지정](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles)을 참조하십시오.



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}
