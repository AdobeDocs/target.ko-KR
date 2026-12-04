---
keywords: 타기팅;AP 보고서;자동화된 개인화 보고서;자동 타깃;자동 타깃;자동 타깃 보고서;자동 타깃 보고서;개인화;인사이트;자동화된 세그먼트;faq;자주 묻는 질문;중요 속성
description: Adobe [!DNL Target] 개인화 모델로 정의되는 서로 다른 세그먼트가 자동화된 세그먼트 보고서를 보고 활동의 오퍼/경험에 어떻게 반응하는지 알아봅니다.
title: 자동화된 세그먼트 보고서란 무엇입니까?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ko#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '1223'
ht-degree: 30%
---

# [!UICONTROL 자동화된 세그먼트] 보고서 {#automated-segments-report}

>[!BEGINSHADEBOX]

**이 페이지에서:** 다양한 방문자가 AP 또는 AT 활동의 오퍼 및 경험에 응답하는 방법을 보여 주는 **[!UICONTROL 자동화된 세그먼트]** 보고서에 액세스하고 해석하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 자동화된 세그먼트]** 보고서는 **[!UICONTROL Personalization]**(AP) 및 **[!UICONTROL 자동 타겟]**(AT) 활동의 사용자가 사용할 수 있는 두 개의 **[!UICONTROL Automated Personalization 통찰력]** 보고서 중 하나입니다. 다양한 방문자가 AP 또는 AT 활동의 오퍼와 경험에 다르게 응답하며, 이 보고서는 [!DNL Target] 개인화 모델에서 정의한 다양한 자동화된 세그먼트가 어떻게 응답했는지 보여 줍니다.

활동이 보고서를 표시하기 위해 충족해야 하는 요구 사항에 대해서는 [고려 사항](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations)을 참조하십시오.

## 보고서 액세스 {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

보고서에 액세스하려면 [보고서에 액세스](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports)의 단계에 따라 **[!UICONTROL 자동화된 세그먼트]**(![자동화된 세그먼트 보고서](/help/main/assets/icons/AutomatedSegment.svg) ) 아이콘을 클릭하십시오. 활동을 활성화한 후 적어도 15일 이후에나 보고서를 사용할 수 있습니다.

사용 가능한 날짜 범위는 15일, 30일 및 60일입니다. 보고서를 CSV 형식으로 다운로드하면 다운로드에는 오퍼 또는 경험에 대해 이들 세그먼트가 수행된 방식과 함께 UI에 포함된 상위 세그먼트 이상의 추가적인 자동화된 세그먼트가 포함됩니다.

## 보고서 해석

다음 표에는 보고서를 해석하고 해당 요소를 설명하는 방법이 나와 있습니다.

| 요소 | 세부 사항 |
|--- |--- |
| 왼쪽 패널 | 왼쪽 패널에는 이 활동에 대한 [!DNL Target] 개인화 모델로 식별된 가장 큰 자동화된 세그먼트 중 최대 100개가 나열됩니다. 자동화된 세그먼트는 대상자와 비슷하지만 마케터가 아니라 [!DNL Target] 개인화 모델에 의해 정의됩니다. 자동화된 각 세그먼트는 특정 속성의 특정 값(또는 값 범위)으로 구성됩니다.<br>자동화된 세그먼트가 겹칠 수 있습니다. 자동화된 세그먼트는 1개, 2개, 3개 또는 4개의 속성으로 정의할 수 있습니다. 자세한 내용은 아래 예제를 참조하십시오.<br>개인화 모델 [!DNL Target]에 대한 자세한 내용은 [Random Forest 알고리즘](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)을 참조하세요. 모델이 자동화된 세그먼트를 만드는 데 사용하는 특성에 대한 자세한 내용은 [Target의 Personalization 알고리즘에 대한 데이터 수집](/help/main/c-activities/t-automated-personalization/ap-data.md)을 참조하십시오. |
| 가운데 그래프 | 가운데 그래프는 강조 표시된 자동화된 세그먼트에 대해 활동 콘텐츠가 수행된 방식을 표시합니다. 왼쪽 패널에서 다른 세그먼트를 클릭하면 가운데 그래프가 업데이트됩니다. |
| 파이 차트 | 중앙 패널 위쪽에 있는 파이 차트에는 자동화된 세그먼트의 크기와 활동에서 개인화된 방문의 총 수가 표시됩니다. 개인화된 방문에는 [!DNL Target] 개인화 모델이 오퍼 또는 경험을 선택한 트래픽만 포함됩니다. 컨트롤 트래픽, 전체 승자 모델에서 제공하는 트래픽 및 모델을 계속 교육하는 데 사용되는 무작위 트래픽은 제외됩니다. 세그먼트 크기는 개인화된 방문 횟수만을 기반으로 합니다.<br>![원형 차트](/help/main/c-reports/assets/pie.png) |
| 이중 축 막대 차트 | 이중 축 막대 차트에는 자동화 특정 세그먼트에 대한 오퍼 또는 경험에 따른 방문 및 변환 정보가 포함되어 있습니다. |
| 분홍색 막대 | 분홍색 막대는 전환율을 나타내고, 그래프의 맨 아래 축을 사용합니다. 막대를 마우스로 가리키면 자세한 정보를 볼 수 있습니다. |
| 파란색 막대 | 파란색 막대는 방문 횟수를 나타내며, 그래프의 맨 위 축을 사용합니다. 막대를 마우스로 가리키면 자세한 정보를 볼 수 있습니다. |
| 회색 점선 | 회색 점선은 모든 오퍼 또는 경험과 자동화된 세그먼트에서 활동의 모든 개인화된 방문에 대한 전환율을 나타냅니다. |

### 자동화된 세그먼트 예 1

이 자동화 세그먼트는 한 개의 속성만 기반으로 하여 정의됩니다. 자동화된 세그먼트에 포함된 방문자가 일반적인 작업 시간이나 주말 이외의 평일에 이 AP 활동을 확인했습니다.

![자동화된 세그먼트 보고서 예제 1](/help/main/c-reports/assets/automated_segment_example_1.png)

### 자동화된 세그먼트 예 2

이 자동화 세그먼트는 두 개의 속성을 기반으로 정의됩니다. 이 AP 활동을 본 이 자동화된 세그먼트에 포함된 방문자는 현재 방문 페이지 보기가 3개 미만이었으며, 위도 42.57과 47.29 내에 있는 위치를 기반으로 하여(대략 미국의 뉴햄프셔/오리건과 워싱턴/메인 사이에 기반을 둔 회사) 지리적으로 배치되었습니다.

![자동화된 세그먼트 보고서 예 2](/help/main/c-reports/assets/automated_segment_example_2.png)

## FAQ

다음 질문은 **[!UICONTROL 자동화된 세그먼트]** 보고서에 적용됩니다. **[!UICONTROL Personalization Insights]** 보고서에 모두 적용되는 질문이 있으면 [자주 묻는 질문](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions)을 참조하세요.

+++ 자동화된 세그먼트란 무엇입니까?

자동화된 세그먼트는 대상자와 비슷하지만 마케터가 아니라 [!DNL Target] 개인화 모델에 의해 정의됩니다.

자동화된 세그먼트는 특정 속성의 특정 값(또는 값 범위)으로 구성됩니다. [보고서 해석](#interpret-the-report)의 예제를 참조하십시오. 자동화된 세그먼트는 상호 배타적이지 않습니다. 서로 겹칩니다.

[!DNL Target] 개인화 모델의 기반이 되는 Random Forest 개인화 알고리즘에 대한 자세한 내용은 [Random Forest 알고리즘](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)을(를) 참조하십시오.

+++

+++ 자동화된 세그먼트의 순서를 결정하는 것은 무엇입니까?

점수는 각 세그먼트의 크기 및 활동의 컨텐츠에 대해 세그먼트가 얼마나 다르게 수행되었는지를 기반으로 하여 각 세그먼트에 대해 계산됩니다. 이러한 입력의 조합은 자동화된 세그먼트의 순서를 결정하므로 서로 다른 콘텐츠에 응답하는 방식에 차이가 큰 더 큰 세그먼트가 세그먼트 목록의 맨 위에 더 가깝게 나타납니다.

세그먼트 카드 내의 속성 순서는 논리를 기반으로 하지 않습니다. 카드의 순서는 위에서 설명한 순위만 기준으로 합니다.

+++

+++ &quot;클릭한 카드 없음&quot;을 사용할 때 다중 카드 AP 경험의 모든 카드에 동일한 전환율이 표시되는 이유는 무엇입니까?

**[!UICONTROL Automated Personalization]**&#x200B;에서 최적화 및 보고는 개별 카드 또는 구성 요소 수준이 아닌 경험 수준에서 평가됩니다. 방문자가 경험에서 하나 이상의 카드를 클릭할 때 **[!UICONTROL 클릭한 모든 카드]** 성공 지표가 하나의 전환을 기록합니다.

클릭은 전체적으로 경험에 기인하므로 해당 경험의 모든 카드는 **[!UICONTROL 자동화된 세그먼트]**&#x200B;를 포함하여 보고서에 동일한 전환 수와 전환율을 표시할 수 있습니다. 이 동작은 **[!UICONTROL Automated Personalization]**&#x200B;이(가) 개별 카드가 아닌 콘텐츠 조합을 최적화하는 방법을 반영합니다.

+++

+++ 왜 일부 오퍼 또는 경험만 자동화된 세그먼트 보고서에 표시됩니까?

AP 및 AT 활동은 오퍼마다 한 개의 모델(AP의 경우)과 경험마다 한 개의 모델(AT의 경우)을 빌드합니다. 이러한 활동은 개인화된 트래픽을 제공하고 빌드된 최소 두 개의 모델로 **[!UICONTROL 개인화 인사이트]**&#x200B;를 작성합니다. **[!UICONTROL Personalization Insights]**&#x200B;에서 일부 오퍼 또는 경험이 표시되지 않으면 특정 오퍼 또는 경험용으로 모델이 만들어지지 않았을 수 있습니다. 확인하려면 활동의 **[!UICONTROL 요약]** 보고서를 보십시오. 오퍼 또는 경험 옆에 있는 시계 아이콘은 해당 모델이 아직 빌드되지 않았음을 나타냅니다.

+++

+++ 자동화된 세그먼트 보고서의 총 방문자 트래픽이 AP 또는 AT 요약 보고서와 일치하지 않는 이유는 무엇입니까?

**[!UICONTROL Personalization 인사이트]** 보고서에는 [!DNL Target] 개인화 모델에서 선택한 콘텐츠를 본 방문자만 포함됩니다. 전체 승자 모델에서 제공하는 제어 트래픽이나 트래픽은 고려하지 않습니다. 이 트래픽 유형을 개인화된 트래픽이라고 합니다.

AP 및 AT의 요약 성능 보고서에는 통제 및 타깃팅된 트래픽이 포함됩니다. 타깃팅된 트래픽에는 개인화된 트래픽뿐만 아니라, 전체 승자 모델을 사용하여 제공된 트래픽과 학습을 계속하는 데 사용되는 임의로 제공된 일부 트래픽이 포함되어 있습니다.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
