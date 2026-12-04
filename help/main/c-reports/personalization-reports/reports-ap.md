---
keywords: 타깃팅;AP 보고서;자동화된 개인화 보고서;활동 수준 보고서;오퍼 수준 보고서;오퍼 세부 사항 보고서;faq
description: Adobe Target에서 Automated Personalization 요약 보고서를 해석하는 방법에 대해 알아봅니다. 이 보고서에서 자동화된 세그먼트 및 중요 속성 보고서로 전환할 수 있습니다.
title: Automated Personalization 요약 보고서는 어떻게 사용합니까?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ko#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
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
source-wordcount: '758'
ht-degree: 5%
---
# Automated Personalization 요약 보고서 {#ap-summary-reports}

>[!BEGINSHADEBOX]

**이 페이지에서:** **[!UICONTROL Automated Personalization]** 활동에 대한 **[!UICONTROL 활동 수준]** 및 **[!UICONTROL 오퍼 수준]** 요약 보고서를 표시하고 해석하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

특화된 요약 보고서는 [!DNL Adobe Target]의 **[!UICONTROL Automated Personalization]** 활동 사용자가 사용할 수 있습니다. 이 팀은 활동 수준 및 각 오퍼 수준에서 임의로 제공된 콘텐츠와 개인화 알고리즘의 성과를 비교합니다.

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]**&#x200B;은(는) [!DNL Target Premium] 솔루션의 일부로 사용할 수 있습니다. [Target Premium 라이선스](/help/main/c-intro/intro.md#premium)가 없는 [!DNL Target Standard]에는 포함되어 있지 않습니다.

## 보고서 표시

보고서는 활동의 **[!UICONTROL 보고서]** 탭에서 사용할 수 있습니다.

1. **[!UICONTROL 활동]** 메뉴에 액세스하고 목록에서 원하는 **[!UICONTROL Automated Personalization]** 활동을 선택합니다.

1. **[!UICONTROL 보고서]** 메뉴에 액세스합니다.

1. (선택 사항) **[!UICONTROL 다운로드]**( ![다운로드 아이콘](/help/main/assets/icons/Download.svg)) 아이콘을 클릭하여 사용 가능한 모든 성공 지표로 분류된 요약 보기(예: 제어 및 타깃팅된 트래픽의 비교)를 다운로드합니다.

**[!UICONTROL 자동화된 개인화]**&#x200B;는 다음 보고서를 제공합니다.

| 보고서 | 세부 사항 |
|--- |--- |
| **[!UICONTROL 활동 수준]** | [활동 수준 보고서](#section_6F72FC5C790B4492B3DCECBFFA971337)를 참조하세요. |
| **[!UICONTROL 오퍼 수준]** | [오퍼 수준 보고서](#section_CAA6409879E349C6906E2BE8156D87A1)를 참조하세요. |
| **[!UICONTROL 자동화된 세그먼트]** | [Personalization 통찰력 보고서](#personalization-insights-reports)를 참조하세요. |
| **[!UICONTROL 중요 속성]** | [Personalization 통찰력 보고서](#personalization-insights-reports)를 참조하세요. |

보고서를 여는 아이콘은 다음 그림에서 강조 표시됩니다.

![보기 아이콘이 강조 표시된 Automated Personalization 활동의 보고서 도구 모음](/help/main/c-reports/assets/summary-report-ap.png)

## 활동 수준 보고서 {#section_6F72FC5C790B4492B3DCECBFFA971337}

**[!UICONTROL 활동 수준]** 보고서는 **[!UICONTROL Automated Personalization]** 알고리즘의 집계 성능을 임의로 제공되는 콘텐츠(제어)의 집계 성능과 비교합니다.

상승도, 신뢰도, 트렌드, 지속 기간 등을 포함하여 A/B 테스트에 대한 결과 해석의 표준 규칙이 여전히 적용됩니다. 결과 해석에 대한 자세한 내용은 [A/Bn 테스트의 통계 계산](/help/main/c-reports/statistical-methodology/statistical-calculations.md)을 참조하십시오.

## 오퍼 수준 보고서 {#section_CAA6409879E349C6906E2BE8156D87A1}

Random Forest 경험에 대한 **[!UICONTROL 오퍼 수준]** 보고서는 임의로 제공된 동일한 오퍼와 각 알고리즘 적용 오퍼의 성능을 비교합니다(제어). 이러한 이유로 이 보기에서 오퍼를 서로 비교하지 마십시오.

**[!UICONTROL 오퍼 수준]** 보고서를 보려면 경험 알고리즘(Random Forest 또는 컨트롤)을 클릭하십시오. 다음 아이콘은 알고리즘 모델의 상태를 나타냅니다.

| 아이콘 | 의미 |
|--- |--- |
| 시계 | 알고리즘 모델이 아직 빌드 중입니다. |
| 확인 표시 | 기본 알고리즘이 설정되었습니다. |

오퍼가 [보고 그룹](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md) 내에 표시될 수 있으며 이러한 보고 그룹을 축소 및 확장할 수 있습니다. 오퍼가 아닌 보고 그룹에서 롤업한 정보를 보려면 표에서 **[!UICONTROL 제어]** 또는 **[!UICONTROL 타깃팅]**&#x200B;을(를) 클릭하십시오.

## 개인화 인사이트 보고서 {#personalization-insights-reports}

**[!UICONTROL 자동화된 세그먼트]** 및 **[!UICONTROL 중요 특성]** 아이콘으로 두 개의 **[!UICONTROL Personalization Insights]** 보고서가 열립니다. **[!UICONTROL 자동화된 세그먼트]** 보고서는 [!DNL Target] 개인화 모델로 정의된 자동화된 세그먼트가 활동의 오퍼 및 경험에 응답하는 방식을 보여줍니다. **[!UICONTROL 중요 특성]** 보고서는 모델에 영향을 준 상위 특성과 해당 모델의 상대적 중요도를 보여줍니다. 자세한 내용은 [자동화된 세그먼트 보고서](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) 및 [중요 특성 보고서](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)를 참조하십시오.

## 활동 수준과 오퍼 수준 데이터 간의 차이점

각 보고서는 서로 다른 요소를 계산하므로 두 보고서의 데이터는 다릅니다.

### 활동 수준 보고서

**[!UICONTROL 활동 수준]** 보고서에 기록된 방문 횟수는 제어 경험(또는 경험)과 &quot;대상&quot; 트래픽에 대한 방문 횟수입니다. 타깃팅된 트래픽에는 탐색 트래픽과 개인화된 트래픽이 혼합되어 있습니다.

### 오퍼 수준 보고서

**[!UICONTROL 오퍼 수준]** 보고서에 기록된 노출 횟수는 각 오퍼의 노출 횟수입니다. 두 개 이상의 위치가 있는 활동에서 모든 보고 그룹의 **[!UICONTROL 오퍼 수준]** 보고서에 기록된 총 방문 수는 **[!UICONTROL 활동 수준]** 보고서의 제어 또는 타깃팅된 트래픽에 대해 기록된 방문 수와 활동의 총 위치 수를 곱한 값과 같습니다.

기본 컨텐츠를 사용할 수 있는 옵션이 있었던 위치에서 발생하는 기본 컨텐츠의 노출은 &quot;기본 컨텐츠&quot; 오퍼 그룹에 기록됩니다. 보고 그룹에 할당되지 않은 오퍼의 노출 횟수는 &quot;그룹화되지 않은&quot; 오퍼 그룹에 기록됩니다.

>[!NOTE]
>
>**[!UICONTROL 오퍼 수준]** 보고서에 기록된 노출 횟수는 **[!UICONTROL 활동 수준]** 보고서에 기록된 방문 횟수의 정수가 아닐 수 있습니다. 이는 인터넷을 통한 보고 데이터 트래픽 캡처에서 발생하는 사소한 불일치(일반적인 불일치율은 5% 미만)에 기인합니다. 활동이 활성화된 후 활동에서 사용 가능한 위치 수가 변경된 경우에도 노출 횟수는 정확한 배수가 아닙니다.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}
