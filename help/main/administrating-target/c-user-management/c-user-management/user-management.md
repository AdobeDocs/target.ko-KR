---
keywords: 사용자 추가;사용자 관리;사용자 권한
description: '[!DNL Adobe Target Standard]에서 [!DNL Adobe Admin Console]을(를) 사용하여 사용자와 사용자의 권한 및 권한을 관리하는 방법에 대해 알아보세요.'
title: 사용자 관리
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 19%
---
# 사용자 관리 {#manage-users}

>[!BEGINSHADEBOX]

**이 페이지에서:** 조직에 적용되는 사용자 관리 지침과 [!DNL Adobe Admin Console]의 [!DNL Target Standard]에 대한 사용자를 추가하고, 사용자 그룹을 만들고, 역할 및 권한을 할당하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Admin Console]에 사용자가 추가되고 사용자의 권한이 관리됩니다. 지침은 조직의 라이선스에 따라 다릅니다. [!DNL Target Standard]은(는) 사용자를 관리하는 반면, [!DNL Target Premium]은(는) 엔터프라이즈 **[!UICONTROL 속성]** 및 **[!UICONTROL 권한]**&#x200B;을(를) 관리합니다.

{{permissions-update}}

>[!NOTE]
>
>**[!UICONTROL 속성]** 및 **[!UICONTROL 권한]** 기능은 [!DNL Target Premium] 솔루션의 일부로 사용할 수 있습니다. 이 기능은 [!DNL Target Premium] 라이센스가 없는 [!DNL Target Standard]에서는 사용할 수 없습니다. 고급 [!DNL Target] Premium 기능에 대한 자세한 내용은 [Target Premium](/help/main/c-intro/intro.md#premium)을 참조하세요.

## 적용되는 지침 {#license}

조직에 Standard 라이선스나 Premium 라이선스가 있는지 확인하려면 [!DNL Target] UI 상단의 **[!UICONTROL 관리]** 링크를 클릭하세요.

| 라이선스 | [!DNL Target] UI의 탭 | 지침 |
|---|---|---|
| [!DNL Target Standard] | **[!UICONTROL 사용자]** 탭이 나타납니다(**[!UICONTROL 관리]** > **[!UICONTROL 사용자]**). **[!UICONTROL 속성]** 탭이 표시되지 않습니다(**[!UICONTROL 관리]** > **[!UICONTROL 속성]**). | [!DNL Adobe Admin Console]에서 사용자를 추가하고 권한을 할당하려면 이 페이지의 다음 섹션에 있는 지침을 따르십시오. |
| [!DNL Target Premium] | **[!UICONTROL 속성]** 탭이 나타납니다(**[!UICONTROL 관리]** > **[!UICONTROL 속성]**). **[!UICONTROL 사용자]** 탭이 표시되지 않습니다(**[!UICONTROL 관리]** > **[!UICONTROL 사용자]**). | [!DNL Adobe Admin Console]에서 사용자를 추가하고 권한을 할당하려면 [엔터프라이즈 사용자 권한](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) 및 [엔터프라이즈 권한 구성](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)의 지침을 따르십시오. |

다음 그림은 [!DNL Target Premium] 계정에 대한 **[!UICONTROL 관리]** 페이지를 보여 줍니다.

![관리 탭](/help/main/administrating-target/assets/premium.png)

## [!DNL Target Standard]의 사용자 {#standard-users}

[!DNL Target Standard] 계정의 사용자 및 권한은 [!DNL Adobe Admin Console]에서 관리됩니다. [!DNL Target] UI에 현재 사용자가 나열되지만 사용자는 Admin Console에 추가되고 관리됩니다.

사용자 및 권한 관리에 대한 자세한 내용은 [제품 및 프로필 관리](https://helpx.adobe.com/kr/enterprise/using/manage-products-and-profiles.html)를 참조하세요.

[!DNL Adobe Target]을(를) 시작할 때 ID(Adobe.com으로 끝남)가 [!DNL Adobe Experience Cloud] 계정에 미리 채워집니다. 이 ID는 새 계정 및 [!DNL Adobe Target] 사용을 지원할 수 있도록 [!DNL Adobe] 팀의 구성원용입니다. 지원을 받으려면 일반적인 방법으로 Adobe 팀에 문의하십시오.

기본적으로 모든 [!DNL Target] 사용자는 **[!UICONTROL 관찰자]** 권한으로 시작합니다.

관리자 사용자는 **[!UICONTROL 사용자]** 목록에 있습니다. 액세스 수준을 변경하려면 시스템 관리자 사용자 중 한 명에게 문의하십시오.

## [!DNL Target]에서 사용자 정보 보기 {#view-users}

[!DNL Target] UI에는 작업 영역별 역할 및 전자 메일 주소를 포함하여 현재 사용자가 나열됩니다. **[!UICONTROL 사용자]** 페이지를 보려면 **[!UICONTROL 관리]** > **[!UICONTROL 사용자]**&#x200B;를 클릭하십시오.

>[!NOTE]
>
>기존 사용자를 관리하거나 새 사용자를 추가하려면 다음 섹션에 설명된 대로 **[!UICONTROL Adobe Admin Console]**&#x200B;을 사용하십시오.

## [!DNL Adobe Admin Console]에 액세스 {#access}

사용자를 관리하는 작업은 [!DNL Adobe Admin Console]에서 수행됩니다. 콘솔에 액세스하려면:

1. 다음 방법 중 하나를 사용합니다.
   * [!DNL Target] 내에서 **[!UICONTROL 관리]** > **[!UICONTROL 사용자]** > **[!UICONTROL 사용자 관리]**&#x200B;를 클릭합니다.
   * 아직 로그인하지 않은 경우 [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/)&#x200B;(으)로 이동한 다음 Adobe ID으로 로그인합니다.
1. 두 개 이상의 조직에 대한 [!DNL Admin Console for Enterprise] 액세스 권한이 있는 경우 상단 탐색 막대의 오른쪽 모서리에 있는 사용자 아바타를 클릭한 다음 원하는 조직을 선택하십시오.

## 사용자 추가 {#add-users}

모든 사용자 관리는 [!DNL Adobe Admin Console for Enterprise]에서 수행해야 합니다. [!DNL Target]의 모든 기존 사용자가 [!DNL Target]에서 [!DNL Admin Console for Enterprise]&#x200B;(으)로 마이그레이션됩니다.

1. [Admin Console](#access)에서 **[!UICONTROL 사용자]** > **[!UICONTROL 사용자]**&#x200B;를 클릭하여 새 사용자를 만들거나 기존 사용자를 편집합니다.
1. [Experience Cloud에서 사용자 및 그룹 관리](https://helpx.adobe.com/kr/enterprise/help/users.html)의 지침을 따릅니다.

## 사용자 그룹 만들기 {#user-groups}

개발자, 분석가, 마케터, 경영진 등과 같은 사용자 그룹을 만들 수 있으며 여러 [!DNL Adobe] 제품 및 작업 영역에서 권한을 할당할 수 있습니다. 다른 [!DNL Adobe] 제품에서 새 팀원에게 적절한 모든 권한을 할당하면 특정 사용자 그룹에 팀원을 추가하는 것만큼 쉽습니다.

1. [Admin Console](#access)에서 **[!UICONTROL 사용자]** > **[!UICONTROL 사용자 그룹]**&#x200B;을 클릭하여 새 사용자 그룹을 만들거나 기존 사용자 그룹을 편집합니다.
1. [Experience Cloud에서 사용자 및 그룹 관리](https://helpx.adobe.com/kr/enterprise/help/users.html)의 지침을 따릅니다.

## 역할 및 권한 지정 {#roles-permissions}

시스템 관리자만 [!DNL Target]에서 사용자 역할을 설정할 수 있습니다. 예를 들어 **[!UICONTROL 표준]** 승인자 사용자는 [!DNL Experience Cloud] 관리자 권한도 보유하고 있지 않으면 관찰자를 승인자로 변경할 수 없습니다.

시스템 관리자 사용자는 시스템에 사용자를 추가해야 합니다. 사용자는 자동으로 추가되지 않습니다. [!DNL Experience Cloud]에서 이메일을 통해 초대되며 계정 등록 전 이메일 주소를 확인해야 합니다.

>[!NOTE]
>
>[!DNL Target]에서 활동을 보려면 적어도 **[!UICONTROL 관찰자]** 역할이 있는 작업 영역에 사용자를 직접 할당해야 합니다. 사용자 그룹만 통한 할당은 충분하지 않습니다. 일반적으로 사용자에게 기본 작업 영역에 대한 액세스 권한을 부여하는 것이 좋습니다.

1. [Admin Console](#access)에서 **[!UICONTROL 제품]**&#x200B;을 클릭한 다음 원하는 제품의 이름을 선택합니다.
1. 원하는 작업 영역(예: 기본 작업 영역)을 클릭합니다.

   **[!UICONTROL 사용자]** 탭에는 해당 작업 영역의 모든 사용자가 표시됩니다.

1. **[!UICONTROL 제품 역할]** 열의 각 사용자에 대한 드롭다운 목록을 사용하여 원하는 권한 역할(**[!UICONTROL 승인자]**, **[!UICONTROL 편집기]**, **[!UICONTROL 관찰자]** 또는 **[!UICONTROL 게시자]**)을 선택하십시오.

   | 역할 | 설명 |
   |---|---|
   | **[!UICONTROL 승인자]** | 활동을 만들고, 편집하고 활성화하거나 중지할 수 있습니다. |
   | **[!UICONTROL 편집기]** | 활동이 라이브 상태가 되기 전에 활동을 만들고 편집할 수 있지만 활동 시작을 승인할 수는 없습니다. |
   | **[!UICONTROL 관찰자]** | 활동을 볼 수 있지만 만들거나 편집할 수는 없습니다. |
   | **[!UICONTROL 게시자]**&#x200B;에서 트윗을 예약할 수 있습니다 | **[!UICONTROL 관찰자]** 역할과 비슷합니다(활동을 볼 수 있지만 만들거나 편집할 수는 없음). 그러나 **[!UICONTROL 게시자]** 역할에는 활동을 활성화할 수 있는 추가 권한이 있습니다. |

자세한 내용은 [Admin Console에서 제품 권한 및 역할 관리](https://helpx.adobe.com/kr/enterprise/help/manage-permissions-and-roles.html)를 참조하십시오.

## 사용자 관리 문제 해결 {#troubleshoot-user-management}

이 단원에서는 [!DNL Target]에서 사용자를 관리할 때 발생할 수 있는 문제와 그 이유를 설명합니다.

* **초대된 사용자가 사용자 목록에 표시되지 않습니다.**

  [!DNL Target]에 초대를 받은 사용자가 [!DNL Adobe Experience Cloud] 계정으로 로그인한 다음 [!DNL Target Standard] 또는 [!DNL Target Premium]에 로그인할 때까지 **[!UICONTROL 사용자]** 목록(**[!UICONTROL 관리]** > **[!UICONTROL 사용자]**)에 표시되지 않습니다.

## 교육 비디오 {#training-video}

+++ Adobe Target 작업 공간 구성 방법

다음 주제를 다룹니다.

* Adobe Target 인터페이스에서 Adobe Admin Console에 액세스(3가지 방법)
* Adobe Admin Console에서 작업 공간 구성:
  * 작업 영역에 사용자 추가
  * 작업 영역에 속성 추가
* 기본 작업 영역 이해

[!DNL Target] **[!UICONTROL 관리]** 메뉴 UI(이전 **[!UICONTROL 설정]**)는 향상된 성능을 제공하고, 새로운 기능을 출시할 때 필요한 유지 관리 시간을 줄이고, 제품 전반에 걸쳐 사용자 경험을 개선할 수 있도록 새롭게 디자인되었습니다. 다음 비디오에서 설명하는 정보는 일반적으로 정확하지만 옵션이 약간 다른 위치에 있을 수 있습니다. 업데이트된 비디오는 곧 게시될 예정입니다.

>[!VIDEO](https://video.tv.adobe.com/v/3421734?captions=kor)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
