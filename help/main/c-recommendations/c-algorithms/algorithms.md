---
keywords: 권장 사항;권장 사항 활동;기준;알고리즘;권장 사항 키;사용자 지정 키;업계 카테고리;소매;전자 상거래;리드 생성;b2b;금융 서비스;미디어;게시
description: Adobe [!DNL Target] [!DNL Recommendations]에서 기준을 사용하는 방법을 알아봅니다.
title: '[!DNL Target] 권장 사항에서 기준을 사용하는 방법'
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Recommendations
role: User
level: Beginner, Intermediate
exl-id: a6e4c857-f991-4293-9d33-8d7c2ca5dade
TQID: 'https://experienceleague.adobe.com/Wo7I3piBQ7zwYF7kqRphDeWjcBCpyvIvTkwKK0t0f9U'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 5%
---
# [!UICONTROL 기준] 시작 {#get-started-criteria}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target Recommendations]에서 기준이 작동하는 방식과 사용 가능한 업계 카테고리, 알고리즘 유형 및 권장 사항 키 옵션을 알아봅니다.

>[!ENDSHADEBOX]

[!DNL Adobe Target] [!DNL Recommendations]의 **[!UICONTROL 기준]**&#x200B;은(는) 미리 결정된 방문자 동작 집합을 기반으로 추천할 제품이나 콘텐츠를 결정하는 규칙입니다. 기준은 인기 있는 추세, 방문자의 현재 및 과거 행동 또는 유사한 제품 및 콘텐츠를 기반으로 지정할 수 있습니다. 활동에 여러 기준을 추가하여 서로 여러 권장 사항 유형을 테스트할 수 있습니다.

선택한 수직 시장 및 알고리즘 유형에 따라 기준이 생성될 때 사용할 수 있는 옵션이 결정됩니다.

## 업계 카테고리 {#section_936BCFCF234C49A2BEC1C38AAC2D71AF}

기준이 만들어지면 권장 사항 활동의 목표를 기반으로 업계 카테고리가 선택됩니다.

| 업계 카테고리 | 목표 |
|--- |--- |
| **[!UICONTROL 소매/전자 상거래]** | 구매를 발생시키는 전환 |
| **[!UICONTROL 리드 생성/B2B/금융 서비스]** | 구매가 없는 전환 |
| **[!UICONTROL 미디어/게시]** | 참여 |

기타 기준 옵션은 선택한 수직 시장에 따라 달라집니다. 기본 수직 시장을 **[!UICONTROL 관리]** > **[!UICONTROL 권장 사항]** 페이지에서 설정하거나 각 기준에 수직 시장을 지정할 수 있습니다.

## 알고리즘 유형 {#section_885B3BB1B43048A88A8926F6B76FC482}

선택한 알고리즘 유형에 따라 사용 가능한 알고리즘이 결정됩니다. 다음 표에서는 알고리즘 유형 및 함께 제공되는 알고리즘에 대해 설명합니다.

| 알고리즘 유형 | 사용 시기 | 사용 가능한 알고리즘 |
| --- | --- | --- |
| **[!UICONTROL 장바구니 기반]** | 사용자의 장바구니 콘텐츠를 기반으로 추천을 제공합니다. | <ul><li>**[!UICONTROL 열람한 사람, 열람한 사람]**</li><li>**[!UICONTROL 열람한 사람, 구입한 사람]**</li><li>**[!UICONTROL 구매한 사람, 구매한 사람]**</li></ul>자세한 내용은 *추천 키를 기반으로 추천*&#x200B;의 [장바구니 기반](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md#cart-based)을 참조하세요. |
| **[!UICONTROL 인기도 기반]** | 사이트 전체에서 항목의 전체 인기 또는 사용자의 즐겨찾기나 가장 많이 본 카테고리, 브랜드, 장르 등의 항목 인기도를 기반으로 추천을 수행합니다. | <ul><li>**[!UICONTROL 사이트에서 가장 많이 본 항목]**</li><li>**[!UICONTROL 범주별 가장 많이 본 항목]**</li><li>**[!UICONTROL 가장 많이 본 항목 특성]**</li><li>**[!UICONTROL 프로필 속성별로 가장 많이 조회한 항목]**</li><li>**[!UICONTROL 사이트 전체 최상위 판매자]**</li><li>**[!UICONTROL 범주별 최상위 판매자]**</li><li>**[!UICONTROL 항목 특성별 최상위 판매자]**</li><li>**[!UICONTROL 프로필 특성별 최상위 판매자]**</li><li>Analytics 지표로 **[!UICONTROL 상위]**</li></ul> |
| **[!UICONTROL 항목 기반]** | 사용자가 현재 보고 있거나 최근에 본 항목과 유사한 항목을 기반으로 권장 사항을 만드십시오. | <ul><li>**[!UICONTROL 이 항목을 보고 다른 항목도 본 사람]**</li><li>**[!UICONTROL 이 항목을 보고 다른 항목을 구입한 사람]**</li><li>**[!UICONTROL 이 항목을 구입하고 다른 항목도 구입한 사람]**</li><li>**[!UICONTROL 비슷한 특성을 가진 항목]**</li></ul> |
| **[!UICONTROL 사용자 기반]** | 사용자의 행동을 기반으로 권장 사항을 제공합니다. | <ul><li>**[!UICONTROL 최근에 본 항목]**</li><li>**[!UICONTROL 추천]**</li></ul> |
| **[!UICONTROL 사용자 지정 기준]** | 업로드된 사용자 지정 파일을 기반으로 권장 사항을 제공합니다. | <ul><li>사용자 지정 알고리즘</li></ul> |

각 알고리즘에 대한 자세한 내용은 [권장 사항 키를 기반으로 권장 사항 만들기](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)를 참조하십시오.

## 사용자 지정 권장 사항 키 사용 {#custom-key}

권장 사항은 사용자 지정 프로필 속성의 값을 기반으로 할 수도 있습니다. 예를 들어 사용자가 가장 최근에 큐에 추가한 동영상을 기반으로 권장 동영상을 표시할 수 있습니다.

1. **[!UICONTROL 권장 사항]** > **[!UICONTROL 기준]**&#x200B;을 클릭합니다.

1. **[!UICONTROL 기준 만들기]** > **[!UICONTROL 기준 만들기]**&#x200B;를 클릭합니다.

   ![기준 만들기 메뉴가 열려 있는 기준 페이지에 기준 만들기 및 기준 시퀀스 만들기 표시](../assets/criteria_1.png)

1. [기본 정보 섹션](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#info)에 정보를 입력하십시오.

1. [권장 알고리즘](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#rec-algo) 섹션의 **[!UICONTROL 알고리즘 유형]** 목록에서 **[!UICONTROL 항목 기반]**&#x200B;을(를) 선택합니다.

1. **[!UICONTROL 알고리즘]** 목록에서 **[!UICONTROL 이 항목을 본 사람, 본 사람]**&#x200B;을 선택하십시오.

1. **[!UICONTROL 권장 사항 키]** 목록에서 사용자 지정 프로필 특성을 선택합니다(예: **[!UICONTROL Watchlist에 추가된 마지막 표시]**).

   >[!NOTE]
   >
   >사용자 지정 프로필 매개 변수는 JavaScript, API 또는 통합을 통해 [!DNL Target]에 전달할 수 있습니다. 사용자 지정 프로필 특성에 대한 자세한 내용은 [방문자 프로필](/help/main/c-target/c-visitor-profile/visitor-profile.md)을 참조하세요.

   ![알고리즘 유형, 알고리즘 및 권장 사항 키 목록이 있는 권장 사항 알고리즘 섹션을 보여 주는 기준 만들기 대화 상자](../assets/criteria_2.png)

## 기준 정보 보기 {#section_7162DE58E4594FD688A4D7FDB829FD8B}

기준 세부 정보에는 기준이 구성되는 방식과 기준을 사용하는 활동이 표시됩니다.

1. 기준 목록을 표시하려면 **[!UICONTROL 권장 사항]** > **[!UICONTROL 기준]**&#x200B;을 클릭하십시오.

1. **[!UICONTROL 이름]** 열에서 원하는 기준을 클릭합니다.

1. **[!UICONTROL 특성]** 및 세부 정보 섹션에서 선택한 기준에 대한 일반 정보를 봅니다. 해당 **[!UICONTROL 이름]**, **[!UICONTROL 설명]**, **[!UICONTROL 수직 시장]**, **[!UICONTROL 페이지 유형]**, **[!UICONTROL 권장 사항 키]**, **[!UICONTROL 권장 사항 논리]**, **[!UICONTROL 알고리즘 ID]** 및 마지막으로 수정된 정보(날짜 및 알고리즘을 수정한 사람)를 포함합니다.

1. **[!UICONTROL 사용]** 섹션에서 선택한 조건을 참조하는 활동 목록을 봅니다.

   >[!NOTE]
   >
   >**[!UICONTROL 알고리즘 사용]** 기능은 현재 [!DNL Recommendations] 활동에만 지원됩니다. 이 기능은 현재 [오퍼로서 권장 사항](/help/main/c-recommendations/recommendations-as-an-offer.md)을 포함하는 **[!UICONTROL A/B 테스트]**, **[!UICONTROL 자동 할당]**, **[!UICONTROL 자동 타겟]** 및 **[!UICONTROL 경험 타깃팅]**(XT) 활동에 대해 지원되지 않습니다.

   ![특성 및 세부 정보 섹션과 사용 섹션이 강조 표시된 기준 세부 정보](../assets/criteria_3.png)

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-algorithms-algorithms.md}}
