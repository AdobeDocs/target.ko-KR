---
keywords: 환경;문제 해결;ubox;리디렉션;리디렉션;허용 목록;차단 목록;리디렉션;차단 목록
description: Adobe [!DNL Target]에서 환경을 사용하여 쉽게 관리하고 개별적으로 보고하기 위해 사이트 및 사전 프로덕션 환경을 구성하는 방법에 대해 알아봅니다.
title: 환경
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '712'
ht-degree: 9%
---
# 환경 {#environments}

>[!BEGINSHADEBOX]

**이 페이지에서:** 환경을 추가, 이름 변경 및 삭제하고, 보고할 기본 환경을 설정하고, 환경별로 권장 사항 컬렉션 및 제외를 필터링하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

간편한 관리 및 개별 보고를 위해 사이트 및 사전 프로덕션 환경을 구성합니다.

관리하기 쉽도록 호스트는 환경으로 번들됩니다. 예를 들어 수십 개의 호스트를 두 개 또는 세 개의 환경으로 그룹화할 수 있습니다. 사전 설정된 환경은 **[!UICONTROL 프로덕션]**, **[!UICONTROL 스테이징]** 및 **[!UICONTROL 개발]**&#x200B;입니다. 새 환경을 추가하고 기존 환경의 이름을 변경할 수 있습니다.

기본 환경인 하나의 환경은 **[!UICONTROL 프로덕션]**(으)로 사전에 이름이 지정됩니다. 이 기본 환경은 이름이 변경되더라도 삭제할 수 없습니다. [!DNL Target]은(는) 이 위치에서 승인된 최종 활동 및 테스트가 제공되는 것으로 가정합니다.

새 웹 사이트 또는 도메인에서 [!DNL Target] 요청을 받으면 도메인이 항상 **[!UICONTROL 프로덕션]** 환경에 표시됩니다. **[!UICONTROL 프로덕션]** 환경의 설정을 변경할 수 없으므로 알 수 없거나 새 사이트에서는 활성 상태이고 준비된 콘텐츠만 볼 수 있습니다. 또한 호스트 관리를 사용하면 활동이 활성화되기 전에 테스트, 스테이징 및 개발 환경에서 새로운 활동 및 콘텐츠의 품질을 보장할 수 있습니다.

{{permissions-update}}

환경을 관리하려면 **[!UICONTROL 관리]** > **[!UICONTROL 환경]**&#x200B;을 클릭하세요.

## 환경 관리 {#manage-environments}

>[!NOTE]
>
>**[!UICONTROL 프로덕션]** 환경은 삭제할 수 없지만 이름을 바꿀 수는 있습니다.

더 쉬운 관리 및 개별 보고를 위해 사전 설정된 **[!UICONTROL 프로덕션]**, **[!UICONTROL 스테이징]** 및 **[!UICONTROL 개발]** 환경 이상의 새 환경 그룹 호스트. 환경이 더 이상 필요하지 않으면 이름을 바꾸거나 삭제할 수도 있습니다.

환경을 추가하려면 다음 작업을 수행하십시오.

1. **[!UICONTROL 환경]** 목록에서 **[!UICONTROL 환경 추가]**&#x200B;를 클릭합니다.

   ![](assets/env_create_1.png)

1. 환경에 대해 수사적 이름을 지정합니다.

1. 환경에 대해 원하는 활성 모드를 **[!UICONTROL 활성 활동]**&#x200B;과 **[!UICONTROL 활성 및 비활성 활동]** 중에서 지정합니다.

   **[!UICONTROL 활성 및 비활성 활동]**&#x200B;이 지정되면 이 환경의 호스트도 비활성 활동을 표시합니다.

   ![](assets/env_create_2.png)

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

1. 만든 **[!UICONTROL 환경]**&#x200B;을 관리하려면 **[!UICONTROL 편집]** 아이콘을 클릭하십시오.

   ![](assets/env_create_3.png)

1. 더 이상 필요하지 않은 환경을 삭제하려면 **[!UICONTROL 삭제]** 아이콘을 클릭합니다.

1. **[!UICONTROL 삭제]**&#x200B;를 클릭하여 삭제를 확인합니다.

## 보고를 위한 기본 환경 설정 {#default-environment}

하나의 환경을 모든 활동 보고서에 대한 기본값으로 선택할 수 있습니다. **[!UICONTROL Production]**&#x200B;이(가) 기본이면 알 수 없는 모든 호스트가 자동으로 추가되고 해당 호스트의 보고서 데이터가 기본 보고서 보기에 포함됩니다. 대신 &quot;깨끗한&quot; 환경을 만들면 핵심 사이트와 도메인만 포함됩니다.

보고할 기본 환경을 설정하려면 **[!UICONTROL 환경]** 목록에서 시작 아이콘을 클릭합니다.

![](assets/env_create_4.png)

>[!NOTE]
>
>[!DNL Recommendations] 사용자는 호스트가 호스트 그룹을 전환할 경우 자신들의 행동 데이터베이스와 제품 데이터베이스를 다시 구축해야 합니다.
>
> [!DNL Adobe Experience Platform] 데이터 스트림[&#128279;](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=ko#target){target=_blank}에 기본 환경이 지정된 경우 이 설정은 [!DNL Target]의 설정을 무시합니다.

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."} 권장 사항: 환경(호스트 그룹)별로 컬렉션 및 제외 필터링 {#recs-environment}

{{premium-note}}

선택한 환경(호스트 그룹)에 대해 권장 사항 컬렉션 및 제외 콘텐츠를 미리 볼 수 있습니다. **[!UICONTROL 개발]** 및 **[!UICONTROL 프로덕션]** 환경, 다른 브랜드 또는 다른 지역처럼 카탈로그에서 사용 가능한 항목을 다양한 용도로 구분하는 데 환경을 사용할 수 있습니다.

기본적으로 카탈로그 검색, 컬렉션 및 제외의 미리 보기 결과는 기본 호스트 그룹을 기반으로 합니다. 다른 호스트 그룹을 선택하여 **[!UICONTROL 환경]** 필터를 사용하여 결과를 미리 볼 수 있습니다. 선택한 환경을 변경한 후 **[!UICONTROL 검색]**&#x200B;을 클릭하여 반환된 결과를 업데이트합니다.

기본적으로 항목을 만들거나 업데이트할 때 환경 ID를 지정하지 않는 한 새로 추가된 항목은 모든 호스트 그룹에서 사용할 수 있습니다.

>[!NOTE]
>
>전달되는 권장 사항은 요청에 지정된 호스트 그룹 또는 환경 ID에 따라 다릅니다.

제품이 보이지 않는 경우 올바른 호스트 그룹이 사용되었는지 확인하십시오. 예를 들어, 스테이징 환경을 사용하도록 권장 사항을 설정하고 호스트 그룹을 스테이징으로 설정하면 제품을 표시하기 위해 스테이징 환경에서 컬렉션을 다시 만들어야 할 수 있습니다. 각 환경에서 사용 가능한 제품을 확인하려면 각 환경에서 카탈로그 검색을 사용하십시오.

**[!UICONTROL 환경]** 필터는 [!DNL Target] UI의 다음 위치에서 사용할 수 있습니다.

* 카탈로그 검색(**[!UICONTROL 권장 사항]** > **[!UICONTROL 카탈로그 검색]**)
* 컬렉션 만들기 대화 상자(**[!UICONTROL 권장 사항]** > **[!UICONTROL 컬렉션]** > **[!UICONTROL 새로 만들기]**)
* 컬렉션 업데이트 대화 상자(**[!UICONTROL 권장 사항]** > **[!UICONTROL 컬렉션]** > **[!UICONTROL 편집]**)
* 제외 만들기 대화 상자(**[!UICONTROL 권장 사항]** > **[!UICONTROL 제외]** > **[!UICONTROL 새로 만들기]**)
* 제외 업데이트 대화 상자(**[!UICONTROL 권장 사항]** > **[!UICONTROL 제외]** > **[!UICONTROL 편집]**)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
