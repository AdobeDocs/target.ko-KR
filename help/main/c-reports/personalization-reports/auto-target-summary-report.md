---
keywords: 보고서;자동 타겟;자동 타겟;AT;보고서
description: Adobe Target에서 자동 타겟 요약 보고서를 해석하는 방법을 알아봅니다. 이 보고서에서 자동화된 세그먼트 및 중요 속성 보고서로 전환할 수 있습니다.
title: 자동 타겟 요약 보고서는 어떻게 사용합니까?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '699'
ht-degree: 5%
---
# [!UICONTROL Auto-Target 요약 보고서] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**이 페이지에서:** 개인화된 경험과 임의로 제공된 경험의 성능을 비교하는 **[!UICONTROL 자동 타겟 요약]** 보고서를 표시하고 해석하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 자동 타겟 요약]** 보고서는 **[!UICONTROL 자동 타겟]** 활동의 개인화 알고리즘이 임의로 제공된 경험과 비교하여 어떻게 수행되는지 보여줍니다. [!DNL Adobe Target]의 활동 결과를 평가하는 데 도움이 됩니다.

>[!NOTE]
>
>**[!UICONTROL 자동 타겟]**&#x200B;은(는) [!DNL Target Premium] 솔루션의 일부로 사용할 수 있습니다. [Target Premium 라이선스](/help/main/c-intro/intro.md#premium)가 없는 [!DNL Target Standard]에는 포함되어 있지 않습니다.

## 보고서 표시

보고서는 활동의 **[!UICONTROL 보고서]** 탭에서 사용할 수 있습니다.

1. **[!UICONTROL 활동]** 페이지에서 원하는 **[!UICONTROL 자동 타겟]** 활동을 클릭합니다. 긴 활동 목록을 필터링하려면 [보고서 표시](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)를 참조하세요.
1. **[!UICONTROL 보고서]** 탭을 클릭한 다음 표시할 보기 아이콘을 클릭합니다.

   | 아이콘 | 보고서 |
   |--- |--- |
   | **[!UICONTROL 테이블 보기]**( ![테이블 보기 아이콘](/help/main/assets/icons/Table.svg) ) | 보고서를 표로 표시합니다. [테이블 보기](#table-view)를 참조하세요. |
   | **[!UICONTROL 그래프 보기]**( ![그래프 보기 아이콘](/help/main/assets/icons/GraphTrend.svg) ) | 보고서를 그래프로 표시합니다. [그래프 보기](#graph-view)를 참조하세요. |
   | **[!UICONTROL 자동화된 세그먼트]**( ![자동화된 세그먼트 보고서](/help/main/assets/icons/AutomatedSegment.svg) ) | [**[!UICONTROL 자동화된 세그먼트&#x200B;]**&#x200B;보고서](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). |
   | **[!UICONTROL 중요 특성]**( ![중요 특성 아이콘](/help/main/assets/icons/ViewList.svg) ) | [**[!UICONTROL 중요 특성&#x200B;]**&#x200B;보고서](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). |

## 표 보기 {#table-view}

다음 섹션에서는 **[!UICONTROL 자동 타겟]** 보고서의 **[!UICONTROL 테이블 보기]**&#x200B;를 해석하는 팁과 고려 사항을 제공합니다.

### 표의 행 및 열

표의 행은 활동의 성과를 이해하는 데 도움이 됩니다.

* 맨 위 두 행은 컨트롤에 할당된 방문자(즉, 임의로 제공된 경험)와 개인화 알고리즘에 할당된 방문자 간의 A/B 테스트 결과를 보여 줍니다. 이 정보는 임의로 제공된 제어와 비교하여 개인화 알고리즘이 수행되는 방식을 측정합니다.
* 나머지 행은 경험 수준의 결과를 보여줍니다. 각 경험에 대해 임의로 제공된 컨트롤로 해당 경험을 표시한 방문자의 평균 응답과 개인화 알고리즘으로 경험을 표시한 방문자의 평균 응답을 비교합니다.

테이블의 열에는 방문 횟수, 전환율, 평균 상승도 및 신뢰 수준 및 신뢰도가 표시됩니다. 자세한 내용은 [A/B 테스트의 통계 계산](/help/main/c-reports/statistical-methodology/statistical-calculations.md)을 참조하십시오.

### 모델 아이콘

경험 옆에 있는 녹색 확인 아이콘은 해당 경험에 대해 개인화된 머신 러닝 모델이 생성되었음을 나타냅니다. 시계 아이콘은 모델을 만드는 데 충분한 트래픽이 제공되지 않았음을 나타냅니다.

모델은 경험별로 빌드되므로 일부 경험은 녹색 확인을 표시하고 다른 경험은 시계 아이콘을 표시할 수 있습니다. 이 경우, 모든 경험에 대한 모델 구축 속도를 높이기 위해 빌드되지 않은 모델이 있는 경험에 추가 트래픽이 전송됩니다. 개인화를 시작하려면 적어도 두 개의 경험에 모델이 만들어져 있어야 합니다(녹색 확인).

### 상승도 해석

* 경험 A의 전환율과 경험 B의 전환율을 비교하는 것은 **[!UICONTROL 자동 타겟]**&#x200B;에서 올바른 비교가 아닙니다. 문제는 경험 A가 무작위 방식으로 제공될 때보다 지능적으로 제공될 때(다시 말해, 통제 대비) 더 잘 수행되는지 여부이다. 개인화 알고리즘은 각 개별 경험이 아닌 전체 활동에 대해 성공 지표를 최적화하려고 하므로 개별 경험의 상승도를 해석할 때는 주의하십시오.
* 상승도가 가장 높은 경험은 모집단 내에서 분화가 가장 큰 것으로 이해할 수 있습니다. 즉, 알고리즘에서 해당 특정 경험을 가장 선호하는 세그먼트를 찾았습니다.

## 그래프 보기 {#graph-view}

그래프의 두 드롭다운 목록을 사용하여 원하는 지표, 계산 방법론 등을 선택합니다. 자세한 내용은 [보고서 설정 시작](/help/main/c-reports/c-report-settings/report-settings.md)을 참조하세요.

## 개인화 인사이트 보고서

**[!UICONTROL 자동화된 세그먼트]** 및 **[!UICONTROL 중요 특성]** 아이콘으로 두 개의 **[!UICONTROL Personalization Insights]** 보고서가 열립니다. **[!UICONTROL 자동화된 세그먼트]** 보고서는 [!DNL Target] 개인화 모델로 정의된 자동화된 세그먼트가 활동의 오퍼 및 경험에 응답하는 방식을 보여줍니다. **[!UICONTROL 중요 특성]** 보고서는 모델에 영향을 준 상위 특성과 해당 모델의 상대적 중요도를 보여줍니다. 자세한 내용은 [Personalization 통찰력 보고서](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md)를 참조하십시오.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
