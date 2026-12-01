---
keywords: 사용자 추가;사용자 관리;사용자 권한
description: '[!DNL Adobe Target Standard]에서 [!DNL Adobe Admin Console]을(를) 사용하여 사용자와 사용자의 권한 및 권한을 관리하는 방법에 대해 알아보세요.'
title: '[!DNL Target Standard] 계정에 대한 사용자를 추가하고 권한을 관리하려면 어떻게 해야 합니까?'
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '930'
ht-degree: 57%
---
# 사용자 시작

[!DNL Target Standard] 계정에 대해 [!DNL Adobe Admin Console]에서 사용자를 추가하고 사용자의 권한을 관리합니다.

>[!NOTE]
>
>[!UICONTROL 속성] 및 [!UICONTROL 권한] 기능은 [!DNL Target Premium] 솔루션의 일부로 사용할 수 있습니다. 이 기능은 [!DNL Target] Premium 라이선스가 없는 [!DNL Target] Standard에서는 사용할 수 없습니다.
>
>[!DNL Target] UI 상단의 [!UICONTROL 관리] 링크를 클릭하여 조직에 [!UICONTROL Standard] 또는 [!UICONTROL Premium] 라이선스가 있는지 여부를 알 수 있습니다.
>
>* **[!DNL Target]&#x200B;[!UICONTROL Standard] 고객**: [!UICONTROL 사용자] 탭([!UICONTROL 관리 > 사용자])이 표시되고 **[!UICONTROL 속성]** 탭이 표시되지 않는 경우 조직에 [!DNL Target] [!UICONTROL Standard] 라이선스가 있습니다. [!DNL Target] [!UICONTROL Standard] 고객은 이 문서의 지침에 따라 [!DNL Adobe Admin Console]에서 사용자를 추가하고 권한을 지정해야 합니다.
>
>* **[!DNL Target]Premium 고객**: [!UICONTROL 사용자] 탭과 [!UICONTROL 속성] 탭([!UICONTROL 관리 > 속성])이 표시된다면 조직에 [!DNL Target] Premium 라이선스가 있습니다. [!DNL Target] Premium 고객은 [엔터프라이즈 사용자 권한](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) 및 [엔터프라이즈 권한 구성](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)의 지침에 따라 [!DNL Adobe Admin Console]에서 사용자를 추가하고 권한을 지정해야 합니다.
>
>사용자 및 권한 관리 방법에 대한 자세한 내용은 *Enterprise 및 Teams 사용 안내서*&#x200B;의 [제품 및 프로필 관리](https://helpx.adobe.com/kr/enterprise/using/manage-products-and-profiles.html)를 참조하십시오.

[!DNL Adobe Target]을 시작하면 [!DNL Adobe Experience Cloud] 계정에 미리 채워져 있는 ID(Adobe.com으로 끝남)를 발견하게 됩니다. 이들 ID는 [!DNL Adobe] 팀원을 위한 것으로, 이를 통해 도움이 필요한 경우 새 계정 및 [!DNL Adobe Target] 사용에 대한 지원을 받을 수 있습니다. 지원을 받으려면 일반적인 방법으로 Adobe 팀에 문의하십시오.

사용자가 [!DNL Adobe Experience Cloud] 계정을 사용하여 로그인한 다음 [!DNL Target]에 로그인해야 [!UICONTROL 사용자] 페이지에 새 사용자가 표시됩니다.

기본적으로 모든 [!DNL Target]명의 사용자는 [!UICONTROL 관찰자] 권한으로 시작합니다.

관리자 사용자는 [!UICONTROL 사용자] 목록에 있습니다. 액세스 수준을 변경해야 하는 경우 시스템 관리자 사용자 중 한 명에게 문의하십시오.

## [!DNL Target] 내에서 사용자 정보 보기

[!DNL Target] UI에서 사용자의 작업 영역별 역할 및 이메일 주소를 포함하여 현재 사용자 목록을 볼 수 있습니다.

[!UICONTROL 사용자] 페이지를 보려면 **[!UICONTROL 관리]** > **[!UICONTROL 사용자]**&#x200B;를 클릭하십시오.

>[!NOTE]
>
>기존 사용자를 관리하거나 새 사용자를 추가하려면 아래에 설명된 대로 [!UICONTROL Adobe Admin Console]을(를) 사용해야 합니다.

## [!DNL Adobe Admin Console]에 액세스 {#access}

[!DNL Adobe Admin Console]에서 수행되는 작업의 경우 다음 단계에 따라 콘솔에 액세스하십시오.

1. [!DNL Target] 내에서 **[!UICONTROL 관리]** > **[!UICONTROL 사용자]** > **[!UICONTROL 사용자 관리]**&#x200B;를 클릭합니다.

   또는

   [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/)로 이동한 다음 이미 로그인하지 않았다면 Adobe ID를 사용하여 로그인합니다.

1. (조건부) 하나 이상의 조직에 대한 [!DNL Admin Console for Enterprise] 액세스 권한을 보유하고 있는 경우 내비게이션 바의 오른쪽 또는 상단에 있는 사용자 아바타를 클릭한 다음 원하는 조직을 선택하십시오.

## 사용자 추가 {#add-users}

모든 사용자 관리는 [!DNL Adobe Admin Console for Enterprise]에서 수행해야 합니다. 그러나 [!DNL Target]의 모든 기존 사용자는 [!DNL Target]에서 [!DNL Admin Console for Enterprise]로 마이그레이션됩니다.

1. [Admin Console](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#section_79796E0227D048F59BAE0AB02E544EBE)에서 **[!UICONTROL 사용자]** > **[!UICONTROL 사용자]**&#x200B;를 클릭하여 새 사용자를 만들거나 기존 사용자를 편집합니다.
1. *Enterprise 사용 안내서*&#x200B;의 [Experience Cloud에서 사용자 및 그룹 관리](https://helpx.adobe.com/kr/enterprise/help/users.html)에 있는 지침을 따릅니다.

## 사용자 그룹 만들기 {#user-groups}

개발자, 분석가, 마케터, 경영진 등과 같은 사용자 그룹을 만든 다음 여러 [!DNL Adobe] 제품 및 작업 영역에서 권한을 지정할 수 있습니다. 새 팀원에게 다른 [!DNL Adobe] 제품에 대한 모든 적절한 권한을 지정하면 특정 사용자 그룹에 팀원을 쉽게 추가할 수 있습니다.

1. [Admin Console](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#section_79796E0227D048F59BAE0AB02E544EBE)에서 **[!UICONTROL 사용자]** > **[!UICONTROL 사용자 그룹]**&#x200B;을 클릭하여 새 사용자 그룹을 만들거나 기존 사용자 그룹을 편집합니다.
1. *Enterprise 사용 안내서*&#x200B;의 [Experience Cloud에서 사용자 및 그룹 관리](https://helpx.adobe.com/kr/enterprise/help/users.html)에 있는 지침을 따릅니다.

## 역할 및 권한 지정 {#roles-permissions}

시스템 관리자만 [!DNL Target]에서 사용자 역할을 설정할 수 있습니다. 예를 들어 [!UICONTROL 표준] 승인자 사용자는 [!DNL Experience Cloud] 관리자 권한도 보유하고 있지 않으면 관찰자를 승인자로 변경할 수 없습니다.

시스템 관리자 사용자는 시스템에 사용자를 추가해야 합니다. 사용자는 자동으로 추가되지 않습니다. [!DNL Experience Cloud]에서 이메일을 통해 초대되며 계정 등록 전 이메일 주소를 확인해야 합니다.

>[!NOTE]
>
>[!DNL Target]에서 활동을 보려면 적어도 [!UICONTROL 관찰자] 역할이 있는 작업 영역에 사용자를 직접 할당해야 합니다. 사용자 그룹만 통한 할당은 충분하지 않습니다. 일반적으로 사용자에게 기본 작업 영역에 대한 액세스 권한을 부여하는 것이 좋습니다.

1. [Admin Console](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#section_79796E0227D048F59BAE0AB02E544EBE)에서 **[!UICONTROL 제품]**&#x200B;을 클릭한 다음, 원하는 제품의 이름을 선택합니다.

1. 원하는 작업 영역(예: 기본 작업 영역)을 클릭합니다.

   [!UICONTROL 사용자] 탭에는 해당 작업 영역의 모든 사용자가 표시됩니다.

1. [!UICONTROL 제품 역할] 열의 각 사용자에 대한 드롭다운 목록을 사용하여 원하는 권한 역할([!UICONTROL 승인자], [!UICONTROL 편집기], [!UICONTROL 관찰자] 또는 [!UICONTROL 게시자])을 선택하십시오.

   | 역할 | 설명 |
   |--- |--- |
   | [!UICONTROL 승인자] | 활동을 만들고, 편집하고 활성화하거나 중지할 수 있습니다. |
   | [!UICONTROL 편집기] | 활동이 라이브 상태가 되기 전에 활동을 만들고 편집할 수 있지만 활동 시작을 승인할 수는 없습니다. |
   | [!UICONTROL 관찰자] | 활동을 볼 수 있지만 만들거나 편집할 수는 없습니다. |
   | [!UICONTROL 게시자]에서 트윗을 예약할 수 있습니다 | [!UICONTROL 관찰자] 역할과 비슷합니다(활동을 볼 수 있지만 만들거나 편집할 수는 없음). 그러나 [!UICONTROL 게시자] 역할에는 활동을 활성화할 수 있는 추가 권한이 있습니다. |

자세한 내용은 *Enterprise 사용 안내서*&#x200B;의 [Admin Console에서 제품 권한 및 역할 관리](https://helpx.adobe.com/kr/enterprise/help/manage-permissions-and-roles.html)를 참조하십시오.

## 교육 비디오: Adobe Target 작업 영역을 구성하는 방법 ![튜토리얼 배지](/help/main/assets/tutorial.png)

학습 목표:

* Adobe Target 인터페이스에서 Adobe Admin Console에 액세스(3가지 방법)
* Adobe Admin Console에서 작업 영역 구성
  * 작업 영역에 사용자 추가
  * 작업 영역에 속성 추가
* 기본 작업 영역 이해

>[!NOTE]
>
>[!DNL Target] [!UICONTROL 관리] 메뉴 UI(이전 [!UICONTROL 설정])는 향상된 성능을 제공하고, 새로운 기능을 출시할 때 필요한 유지 관리 시간을 줄이고, 제품 전반에 걸쳐 사용자 경험을 개선할 수 있도록 새롭게 디자인되었습니다. 다음 비디오에서 설명하는 정보는 일반적으로 정확하지만 옵션이 약간 다른 위치에 있을 수 있습니다. 업데이트된 비디오는 곧 게시될 예정입니다.

>[!VIDEO](https://video.tv.adobe.com/v/3421734?captions=kor)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
