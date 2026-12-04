---
keywords: 사용자 추가;프로젝트;사용자 그룹;속성;작업 공간;속성 관리;속성;at_property;역할;권한
description: Adobe Target에 사용자를 추가하고, 작업 공간, 사용자 그룹 및 속성을 만들고, 구현을 업데이트하고, 역할 및 권한을 지정하는 방법을 알아봅니다.
title: Enterprise 권한 구성
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ko#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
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
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 21%
---
# Enterprise 권한 구성 {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**이 페이지에서:** 사용자를 추가하고, 작업 공간, 사용자 그룹 및 속성을 만들고, `at_property` 매개 변수로 구현을 업데이트하고, [!DNL Target Premium]에 대한 역할 및 권한을 지정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

속성을 만들고 사용자 역할 및 권한을 할당하면 [!DNL Adobe Admin Console for Enterprise] 및 [!DNL Target] UI의 작업이 포함됩니다. 다음 표에는 이러한 작업이 수행되는 순서대로 나열되어 있습니다. 다음 섹션에서는 각 작업에 대해 설명합니다.

>[!NOTE]
>
>속성 및 권한 기능은 [Target Premium](/help/main/c-intro/intro.md#premium) 솔루션의 일부로 사용할 수 있습니다. 이 기능은 [!DNL Target Premium] 라이센스가 없는 [!DNL Target Standard]에서는 사용할 수 없습니다.

| 작업 | 수행 위치 |
|---|---|
| [1단계: 사용자 추가(선택 사항)](#add-users) | [!DNL Adobe Admin Console for Enterprise] |
| [2단계: 작업 영역(제품 프로필) 만들기](#create-workspace) | [!DNL Adobe Admin Console for Enterprise] |
| [3단계: 사용자 그룹 만들기(선택 사항)](#create-user-groups) | [!DNL Adobe Admin Console for Enterprise] |
| [4단계: 속성 만들기](#create-properties) | [!DNL Target] UI |
| [5단계: `at_property` 매개 변수를 포함하도록 구현 업데이트](#update-implementation) | [!DNL Adobe Experience Platform]의 [!DNL Target] UI, at.js 함수 또는 태그 |
| [6단계: 역할 및 권한 지정](#specify-roles) | [!DNL Adobe Admin Console for Enterprise] |

## Admin Console 액세스 {#access-console}

[!DNL Adobe Admin Console for Enterprise]에서 수행되는 작업을 수행하려면 콘솔에 액세스해야 합니다.

1. 다음 방법 중 하나를 사용합니다.
   * [!DNL Adobe Target]에서 **[!UICONTROL 관리]** > **[!UICONTROL 속성]** > **[!UICONTROL 작업 영역에 속성 할당]**&#x200B;을 클릭합니다.
   * 아직 로그인하지 않은 경우 [https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/)&#x200B;(으)로 이동한 다음 Adobe ID으로 로그인합니다.
1. 두 개 이상의 조직에 대한 [!DNL Admin Console for Enterprise] 액세스 권한이 있는 경우 상단 탐색 막대의 오른쪽 모서리에 있는 사용자 아바타를 클릭한 다음 원하는 조직을 선택하십시오.

## 1단계: 사용자 추가(선택 사항) {#add-users}

새 **[!UICONTROL 속성]** 기능을 사용하는 경우 [!DNL Adobe Admin Console for Enterprise]에서 모든 사용자 관리를 수행해야 합니다. [!DNL Target]의 모든 기존 사용자가 [!DNL Target]에서 [!DNL Admin Console for Enterprise]&#x200B;(으)로 마이그레이션됩니다.

1. [Admin Console](#access-console)에서 페이지 상단의 **[!UICONTROL 사용자]** 탭 > **[!UICONTROL 사용자 추가]**&#x200B;를 클릭하여 새 사용자를 만들거나 기존 사용자를 편집합니다.
1. [Experience Cloud에서 사용자 및 그룹 관리](https://helpx.adobe.com/kr/enterprise/help/users.html)의 지침을 따릅니다.

## 2단계: 작업 공간(제품 프로필) 만들기 {#create-workspace}

작업 공간(제품 프로필)을 사용하면 조직에서 특정 사용자 세트를 특정 속성 세트에 할당할 수 있습니다. 여러 가지 방식에서 작업 공간은 [!DNL Analytics]의 보고서 세트와 비슷합니다.

조직은 [!DNL Admin Console] 내에 새 작업 영역을 만들고, 이러한 작업 영역에 [!DNL Target] 속성을 할당하고, &quot;기본 Workspace&quot; 구성에서 이러한 새로운 액세스 제한 작업 영역으로 사용자를 이동하여 Enterprise 권한 기능을 활용할 수 있습니다. 고객은 이러한 작업 공간을 사용하여 지역, 비즈니스 단위, 사이트 섹션 또는 선택한 다른 방법으로 서로 다른 팀에 대한 액세스를 구분할 수 있습니다. 사용자는 여러 작업 공간에 속할 수 있으며, 각 작업 공간에서 서로 다른 역할을 가질 수도 있습니다.

1. [!DNL Admin Console]에서 **[!UICONTROL 제품]**&#x200B;을 클릭한 다음 원하는 제품의 이름을 선택합니다.

   ![작업 공간](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. 원하는 작업 공간(제품 프로필) 만들기:

   * **기본 액세스:**&#x200B;기존의 모든 활동은 &quot;기본 액세스&quot;라는 단일 프로젝트로 병합됩니다. 이는 고객에게 영향을 주지 않습니다. 모든 사용자 역할 및 기능은 이 변경 이전과 정확히 동일하게 유지됩니다.

     AEM([!DNL Adobe Experience Manager]), [!DNL Adobe Mobile Services] 및 [!DNL Target Classic]을 통해 만든 모든 활동도 &quot;기본 액세스&quot; 작업 공간에 포함됩니다. 현재 프로젝트를 &quot;기본 액세스&quot;에서 다른 프로젝트로 이동할 수 없습니다.

   * **새 작업 영역(제품 프로필):** 새 권한 기능을 사용하려면 [!DNL Admin Console for Enterprise] 내에서 새 작업 영역을 만들고 작업 영역에 [!DNL Target] 속성을 지정하십시오.

1. [제품 구성 만들기 및 관리](https://helpx.adobe.com/kr/enterprise/help/manage-products-and-configurations.html)의 지침을 따르십시오.

>[!NOTE]
>
>작업 공간 구성에 대한 자세한 내용은 이 문서 끝에 있는 교육 비디오를 참조하십시오.

### 작업 공간 ID 얻기 {#workspace-id}

[Target API](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=ko){target=_blank}에서 엔터프라이즈 권한을 활용하려면 작업 공간 ID를 전달해야 합니다.

1. [Adobe Admin Console](https://adminconsole.adobe.com)에서 **[!UICONTROL 제품]** 탭을 클릭한 다음 왼쪽 메뉴에서 제품을 클릭하여 PLC(작업 공간) 목록을 표시합니다.
1. 원하는 PLC(작업 공간)를 클릭한 다음 아래와 같이 URL에서 &quot;프로필&quot; ID를 찾습니다.

   ![workspaceID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## 3단계: 사용자 그룹 만들기(선택 사항) {#create-user-groups}

개발자, 분석가, 마케터, 경영진 등과 같은 사용자 그룹을 만든 다음 여러 Adobe 제품 및 작업 영역에 권한을 할당할 수 있습니다. 다른 Adobe 제품에서 새 팀원을 할당하면 특정 사용자 그룹에 팀원을 추가하는 것만큼 쉽습니다.

1. Admin Console에서 페이지 상단에 있는 **[!UICONTROL 사용자]** 탭 > **[!UICONTROL 사용자 그룹]**&#x200B;을 클릭하여 새 사용자 그룹을 만들거나 기존 사용자 그룹을 편집합니다.
1. [제품 구성의 사용자 및 그룹 관리](https://helpx.adobe.com/kr/enterprise/help/manage-products-and-configurations.html)의 지침을 따릅니다.

## 4단계: 속성 만들기 {#create-properties}

[!DNL Target]에 모든 호출([!DNL Target] 호출, API 호출 등)을 사용하여 특정 이름/값 쌍을 매개 변수로 추가하여 속성을 사용하도록 설정합니다. 속성은 특정 채널(웹, 모바일, 이메일 및 API/기타)에 속합니다.

1. [!DNL Target]에서 **[!UICONTROL 관리]** > **[!UICONTROL 속성]**&#x200B;을 클릭하여 **[!UICONTROL 속성]** 목록을 표시합니다.
1. **속성 만들기**&#x200B;를 클릭한 다음 필드를 채웁니다.

   * **속성 이름(필수):** 속성에 대한 수사적 이름을 지정합니다.
   * **설명:** 속성에 대한 선택적 설명을 지정합니다.
   * **채널:**&#x200B;속성에 대해 원하는 채널, 즉 웹, 모바일 앱, 이메일 또는 기타/API(예를 들어 셋톱 박스 또는 PlayStation 콘솔)를 선택합니다.

1. **[!UICONTROL 복사]**&#x200B;를 클릭하여 클립보드에 코드를 복사합니다. 이 코드는 [5단계: at_property 매개 변수를 포함하도록 구현을 업데이트](#update-implementation)하는 데 사용됩니다.
1. 완료되면 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

>[!NOTE]
>
>속성 만들기에 대한 자세한 내용은 이 문서의 끝에 있는 교육 비디오를 참조하십시오.

## 5단계: at_property 매개 변수를 포함하도록 구현 업데이트 {#update-implementation}

[!DNL Target] 사용자 권한 기능을 사용하려면 [!DNL Target]에 연결하는 모든 호출([!DNL Target] 호출, API 호출 등)에 `at_property` 매개 변수를 추가해야 합니다.

`at_property` 매개 변수 코드를 획득하려면:

1. [4단계: 속성 만들기](#create-properties)에서 클립보드에 복사된 구현 코드를 사용합니다. 해당 코드를 사용할 수 없는 경우 다시 가져옵니다.

   1. [!DNL Target]에서 **[!UICONTROL 관리]** > **[!UICONTROL 속성]**&#x200B;을 클릭하여 **[!UICONTROL 속성]** 목록을 표시합니다.
   1. **[!UICONTROL 마지막 업데이트]** 열 위에 마우스 포인터를 가져가 원하는 속성을 표시하고 **[!UICONTROL 코드]** 아이콘(![코드 아이콘](/help/main/assets/icons/Code.svg))을 클릭합니다.

      ![속성 가리키기 코드](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. 강조 표시된 구현 코드를 마우스 오른쪽 단추로 클릭하여 클립보드에 복사합니다.

1. 이전 단계에서 얻은 구현 코드로 [!DNL Target] 구현을 업데이트합니다. [!DNL Target] 구현을 업데이트하는 방법에는 여러 가지가 있습니다. 예를 들어, 웹 페이지에는 다음 방법을 사용할 수 있습니다.

   * **[!DNL Adobe Experience Platform]:** 내의 태그에 있는 &quot;사용자 지정 매개 변수&quot;를 통해 자세한 내용은 [Mbox 매개 변수 추가](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=ko#add-mbox-params)를 참조하십시오.
   * **targetPageParamsAll() 함수를 통해:** at.js 참조 위의 `<head>` 태그에 다음 코드를 넣습니다.

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     at.js를 사용하여 이 작업을 수행하는 방법에 대한 자세한 내용은 [targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=en){target=_blank}을 참조하십시오.

## 6단계: 역할 및 권한 지정 {#specify-roles}

1. Admin Console에서 **[!UICONTROL 제품]**&#x200B;을 클릭한 다음 원하는 제품의 이름을 선택합니다.

   ![작업 공간](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. 원하는 프로필의 이름을 클릭합니다(예: 기본 Workspace).

   ![기본 작업 영역](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. **[!UICONTROL 사용자]**&#x200B;를 클릭합니다. **[!UICONTROL 사용자]** 탭에는 해당 작업 영역의 모든 사용자가 표시됩니다.

   ![구성 사용자](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. **[!UICONTROL 제품 역할]** 열의 각 사용자에 대한 드롭다운 목록을 사용하여 원하는 권한 역할(승인자, 편집자, 관찰자 또는 게시자)을 선택합니다. 각 역할에 대한 설명은 [용어 및 정의](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)를 참조하십시오.

자세한 내용은 [Admin Console에서 제품 권한 및 역할 관리](https://helpx.adobe.com/kr/enterprise/help/manage-permissions-and-roles.html)를 참조하십시오.

## 교육 비디오 {#training-videos}

다음 비디오에는 이 문서에서 설명한 개념에 대한 자세한 정보가 포함되어 있습니다.

>[!NOTE]
>
>[!DNL Target] **[!UICONTROL 관리]** 메뉴 UI(이전 **[!UICONTROL 설정]**)는 향상된 성능을 제공하고, 새로운 기능을 출시할 때 필요한 유지 관리 시간을 줄이고, 제품 전반에 걸쳐 사용자 경험을 개선할 수 있도록 새롭게 디자인되었습니다. 다음 비디오의 정보는 일반적으로 정확하지만, 옵션이 약간 다른 위치에 있을 수 있습니다. 업데이트된 비디오는 곧 게시될 예정입니다.

+++ Adobe Target 작업 공간 구성 방법(6:55)

이 비디오에서는 작업 공간을 만드는 방법을 설명합니다.

* Adobe Target 인터페이스에서 Adobe Admin Console에 액세스(3가지 방법)
* Adobe Admin Console에서 작업 공간 구성:
  * 작업 영역에 사용자 추가
  * 작업 영역에 속성 추가
* 기본 작업 영역 이해

>[!VIDEO](https://video.tv.adobe.com/v/3421734?captions=kor)

+++

+++ Adobe Target에서 속성을 만드는 방법(3:05)

이 비디오는 다음 주제를 다룹니다.

* [!DNL Adobe Target] 인터페이스에서 속성을 만드는 방법
* 속성 구현에 포함할 속성 토큰을 생성하는 방법
* 세 가지 구현 방법은 다음과 같습니다.
  * 웹
  * 모바일 앱
  * 이메일, 셋톱 박스 또는 API 호출

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}
