---
keywords: 권장 사항;권장 사항 활동;기준;알고리즘
description: Adobe [!DNL Target] 권장 사항 활동에서 사용할 기준(추천할 제품 또는 콘텐츠를 결정하는 규칙)을 선택하는 방법을 알아봅니다.
title: 권장 사항 활동에 대한 기준을 선택하려면 어떻게 해야 합니까?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Recommendations
role: User
level: Intermediate
exl-id: 119227ec-88c3-4de9-b2cf-f7d5fa2e98f6
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 62%
---
# 기준 선택

[!DNL Adobe Target Recommendations] 활동에서 사용할 [기준](/help/main/c-recommendations/c-algorithms/algorithms.md)을(를) 선택하십시오. 기준은 사전 결정된 방문자 행동 세트를 기준으로 추천할 제품을 결정하는 규칙입니다.

두 개 이상의 기준을 추가하여 여러 권장 사항 유형을 서로 비교하면서 테스트할 수 있습니다.

여러 기준을 선택하는 경우 선택한 기준 간에 트래픽이 균일하게 분할됩니다. 예를 들어, 두 개의 기준을 선택했으며 기본 콘텐츠를 활동 참여자의 20%에게 표시하도록 활동이 디자인된 경우 활동 참여자의 40%에게 각 기준에 따른 권장 사항이 표시됩니다. 각 기준의 백분율을 변경하는 옵션은 없습니다.

* 기존 기준을 검색하려면(예를 들어, 많은 기준 카드가 표시되는 경우) 원하는 기준이 나타날 때까지 검색 필드에 입력한 다음, 기준을 선택하고 **[!UICONTROL 완료]**&#x200B;를 클릭합니다.

  일부 기준은 [!DNL Recommendations]에서 제공됩니다. 사용자와 팀이 고유의 사용자 지정 기준을 만들 수도 있습니다.

* 새 기준을 만들려면 **[!UICONTROL 기준 만들기]** > **[!UICONTROL 기준 만들기]**&#x200B;를 클릭한 다음 새 기준에 대한 정보를 입력하십시오. 새 기준 만들기에 대한 내용은 [새 기준 만들기](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#create-criteria)를 참조하십시오.

**기준을 선택하려면 다음을 수행하십시오.**

1. [새 권장 사항을 만드는 중](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity) **[!UICONTROL 기준 선택]** 대화 상자에서 하나 이상의 기준을 찾아 선택합니다.

   **[!UICONTROL 업계 유형]** 필터, **[!UICONTROL 페이지 유형]** 필터 및 **[!UICONTROL 호환]** 확인란을 사용하여 기준 목록을 필터링할 수 있습니다. 이러한 옵션은 원하는 기준을 찾는 데 도움이 됩니다.

   * **업계 유형:** 업계 유형은 [!DNL Recommendations] 기준을 분류하는 데 사용됩니다. 기본 수직 시장을 변경하려면 **[!UICONTROL 권장 사항]** > **[!UICONTROL 설정]**&#x200B;을 클릭하고 원하는 기본 **[!UICONTROL 수직 시장]** 설정을 선택하십시오.
   * **페이지 유형:**&#x200B;페이지 유형은 권장 사항을 분류하는 데 도움이 됩니다. 각 페이지 유형에 대해 선택할 수 있는 기본 제공 기준도 있습니다.
   * **호환:**&#x200B;선택한 페이지가 필수 데이터를 제공하는 기준만 표시합니다. 모든 기준이 모든 페이지에서 올바르게 실행되지는 않습니다. 페이지 또는 mbox는 호환될 현재 항목/현재 카테고리에 대한 `entity.id` 또는 `entity.categoryId`를 제공해야 합니다. 일반적으로 호환 가능한 기준만 표시하는 것이 가장 좋습니다. 그러나 활동에 대해 호환되지 않는 기준을 사용할 수 있도록 하려면 **[!UICONTROL 호환]** 선택란을 선택 취소하십시오. 이 옵션은 설정에서 비활성화하거나 활성화할 수 있습니다. **[!UICONTROL 권장 사항]** > **[!UICONTROL 설정]**.

1. **[!UICONTROL 다음]**&#x200B;을 클릭하여 [디자인 선택](/help/main/c-recommendations/c-design-overview/design-overview.md) 대화 상자를 표시합니다.

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-t-create-recs-activity-algo-select-rec.md}}
