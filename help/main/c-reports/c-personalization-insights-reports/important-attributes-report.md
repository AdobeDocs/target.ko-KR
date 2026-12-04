---
keywords: 타기팅;AP 보고서;자동화된 개인화 보고서;자동 타깃;자동 타깃;자동 타깃 보고서;자동 타깃 보고서;개인화;인사이트;faq;자주 묻는 질문;중요 속성
description: 개인화 모델에 영향을 준 상위 특성 및 상대적 중요도를 보여 주는 [!UICONTROL 중요 특성] 보고서를 사용하는 방법을 알아봅니다.
title: 중요 속성 보고서란 무엇입니까?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ko#premium newtab=true" tooltip="Target Premium에 포함된 내용을 확인합니다."
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 7%
---
# [!UICONTROL 중요 특성] 보고서 {#important-attributes-report}

>[!BEGINSHADEBOX]

**이 페이지에서:** AP 또는 AT 활동의 개인화 모델에 가장 많은 영향을 준 특성을 보여 주는 **[!UICONTROL 중요 특성]** 보고서에 액세스하고 해석하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL 중요 특성]** 보고서는 **[!UICONTROL Personalization]**(AP) 및 **[!UICONTROL 자동 타겟]**(AT) 활동의 사용자가 사용할 수 있는 두 개의 **[!UICONTROL Automated Personalization 인사이트]** 보고서 중 하나입니다. 다른 활동에서 다른 속성은 모델이 개인화를 결정하는 방법에 대해 다소 중요하며 이 보고서는 모델에 영향을 준 상위 속성과 해당 상대적 중요도를 보여줍니다.

활동이 보고서를 표시하기 위해 충족해야 하는 요구 사항에 대해서는 [고려 사항](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations)을 참조하십시오.

## 보고서 액세스 {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

보고서에 액세스하려면 [보고서에 액세스](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports)의 단계에 따라 **[!UICONTROL 중요 특성]**( ![중요 특성 아이콘](/help/main/assets/icons/ViewList.svg) ) 아이콘을 클릭합니다. 활동을 활성화한 후 적어도 15일 이후에나 보고서를 사용할 수 있습니다.

![중요 특성 아이콘](../assets/attributes_report.png)

사용 가능한 날짜 범위는 15일, 30일 및 60일입니다. 보고서를 CSV 형식으로 다운로드하면 다운로드에는 상위 100개 속성의 전체 목록이 포함되는 반면 UI의 보고서에는 상위 10개 속성만 포함됩니다. 찾고 있는 속성이 보고서에 없는 경우, 그 속성이 활동에 영향을 미치지 않았음을 의미하지는 않습니다. 속성이 상위 100개 속성 목록을 만들지 않았다는 의미일 뿐입니다.

## 보고서 해석

다음 표에는 보고서를 해석하고 해당 요소를 설명하는 방법이 나와 있습니다.

| 요소 | 세부 사항 |
|--- |--- |
| 막대 그래프 | 화면 상단의 다중 색상 막대 그래프를 통해 상대적 중요도 점수를 시각화할 수 있습니다. 각 색상은 표에서 해당 속성 옆의 점에 매핑됩니다. 막대 그래프에서 특정 색상을 마우스로 가리키면 색상이 나타내는 속성을 볼 수도 있습니다. 상위 100개 속성에 대한 중요도 점수가 최대 100%까지 추가됩니다. [!DNL Target] 개인화 모델에서 사용할 수 있는 특성을 추가하는 방법에 대한 자세한 내용은 [Target Personalization 알고리즘을 위한 데이터 업로드](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)를 참조하십시오. |
| 모델 속성 등급 차트 | **모델 특성 순위** 차트에는 [!DNL Target] 개인화 모델이 각 방문자에게 표시할 콘텐츠를 결정하는 방법에 가장 중요한 상위 10개 특성이 포함되어 있습니다. 중요도 점수는 상위 100개 속성과 관련하여 이 활동의 개인화 모델에 특정 속성이 얼마나 중요했는지 보여 줍니다. |

## FAQ {#section_740910A52FA646B4AC9452F98C2F5719}

다음 질문은 **[!UICONTROL 중요 특성]** 보고서에 적용됩니다. **[!UICONTROL Personalization Insights]** 보고서에 모두 적용되는 질문이 있으면 [자주 묻는 질문](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions)을 참조하세요.

+++ 중요 속성 보고서에서 속성 중요도 점수란 무엇입니까?

보고서의 **특성 중요도 순위** 부분에 있는 중요도 점수는 모든 방문자를 식별한 세그먼트로 분할하는 방법을 결정할 때 알고리즘이 가장 중요하게 고려하는 변수를 보여줍니다. 모델에서 사용하는 상위 100개의 각 속성에 백분율 점수가 지정됩니다.

+++

+++ 모델이 교육에 사용하지 않았으면 하는 속성을 제거할 수 있습니까?

예. 차단 목록에 추가하다 API라고도 하는 **[!UICONTROL 모델 API]**&#x200B;를 통해 사용자는 **[!UICONTROL Automated Personalization]**(AP) 및 **[!UICONTROL 자동 타겟]**(AT) 활동을 위한 머신 러닝 모델에 사용되는 특성(기능이라고도 함) 목록을 관리하고 관리할 수 있습니다. 모델에서 하나 이상의 속성을 사용하지 않으려면 모델 API를 사용하여 해당 속성을 차단 목록에 추가하다에 추가합니다.

자세한 내용은 [모델 API 개요](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=ko){target=_blank}를 참조하십시오. API를 사용하여 특성을 차단하려면 [모델 API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=ko){target=_blank}를 참조하십시오.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
