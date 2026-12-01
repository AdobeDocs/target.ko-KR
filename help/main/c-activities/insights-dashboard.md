---
keywords: 활동;활동;통찰력 대시보드
description: '[!UICONTROL Adobe Target 대시보드]를 통해 조직에서 시간이 지남에 따라 [!DNL Target]을(를) 사용하는 방식을 한눈에 표시하여 살펴볼 수 있습니다.'
title: Adobe Target 통찰력 대시보드
feature: Activities
role: User, Leader
level: Beginner
exl-id: 042befcd-025b-4592-a6b2-5dc0b952b031
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '858'
ht-degree: 1%
---
# Adobe Target 통찰력 대시보드 {#insights-dashboard}

>[!BEGINSHADEBOX]

**이 페이지에서:** **[!UICONTROL Adobe Target 대시보드]**&#x200B;를 읽는 방법을 알아보세요. 시간 범위를 선택하는 방법과 KPI, 활동 유형 분류, A/B 테스트 지표 및 시간 경과에 따른 활동 그래프가 표시하는 내용을 알아보세요.

>[!ENDSHADEBOX]

**[!UICONTROL Adobe Target 대시보드]**&#x200B;를 통해 조직에서 시간이 지남에 따라 [!DNL Adobe Target]을(를) 사용하는 방식을 개괄적으로 볼 수 있습니다. 팀이 채택, 활동 볼륨 및 실험 사용을 한 눈에 이해할 수 있도록 도와줍니다.

대시보드는 개별 활동 보고서를 자세히 살펴보지 않고도 [!DNL Target] 사용을 빠르게 확인하려는 실무자와 관련자 모두를 위해 설계되었습니다.

이 대시보드를 검토할 때 다음 사항에 유의하십시오.

* 지표에는 선택한 시간 범위 전에 시작되거나 선택한 시간 범위 이후에 종료된 활동이 포함될 수 있습니다.
* 활동은 라이프사이클에 따라 여러 지표로 카운트될 수 있습니다(예: 게시 및 완료 모두).
* 대시보드는 성능 결과가 아닌 사용 및 채택에 중점을 둡니다.

자세한 결과, 상승도 또는 통계 성능은 [!DNL Adobe Target] 내의 [개별 활동 보고서](../c-reports/reports.md)를 참조하세요.

![](assets/insights-1.png)

## [!UICONTROL Experimentation Accelerator]

대시보드의 배너에서 **[!UICONTROL Experimentation Accelerator]**&#x200B;에 직접 액세스할 수 있습니다. 간단한 진입점으로 실험 워크플로를 간소화하고 실험 설정, 분석 및 결정을 단순화합니다.

## 시간 범위 선택

대시보드에 표시된 데이터의 범위를 지정하려면 시간 범위(예: 마지막 주, 지난해 또는 모든 시간)를 선택합니다. 선택한 시간 범위는 대시보드의 모든 지표와 차트에서 일관되게 적용됩니다.

![](assets/insights-2.png)

선택한 시간 범위의 지표를 해석할 때는 다음 사항을 염두에 두십시오.

* 일부 지표는 시간 범위 내의 어느 시점에서 라이브되었던 활동을 반영합니다.

* 다른 항목은 시간 범위 내에서 생성, 게시 또는 완료된 활동을 반영합니다.

* 따라서 지표 간의 합계가 정확하게 합산되지 않을 수 있습니다. 예를 들어 많은 활동을 같은 시간대 내에 시작하고 완료할 수 있습니다.

고급 메뉴에서 **[!UICONTROL PNG로 다운로드]**&#x200B;를 선택하여 대시보드의 스냅샷을 내보낼 수도 있습니다.

![](assets/insights-3.png)

## 지표

대시보드는 지표를 네 개의 보조 보기로 구성합니다. 각 보기는 [!DNL Target] 사용에 대한 다양한 질문에 답합니다. [KPI](#kpis)에서 활동 수를 한 눈에 볼 수 있도록 요약하고, [활동 유형 분류](#activity-type-breakdown)에서 가장 많이 사용하는 기능을 보여 주고, [A/B 테스트 지표](#ab-testing-metrics)에서 실험 사용을 확대하고, [시간 경과에 따른 활동](#activities-over-time)에서 선택한 시간 범위에 대한 트렌드가 표시됩니다.

### KPI

페이지 맨 위에 있는 KPI 카드는 선택한 시간 범위에 대한 주요 활동 수를 한눈에 요약합니다. 각 카드는 활동 라이프사이클의 서로 다른 단계에 중점을 두므로, 라이브, 수정, 종료 또는 게시되었으므로 전체 사용 및 모멘텀을 신속하게 평가할 수 있습니다.

![](assets/insights-4.png)

**[!UICONTROL 총 라이브 활동]** 지표는 선택한 시간 범위 동안 특정 시점에 라이브되었던 활동 수를 자세히 설명합니다. 선택한 기간 전에 시작되었거나 선택한 기간 후에 종료되었더라도 활동을 트래픽을 적극적으로 제공하는 경우 활동이 라이브로 간주됩니다. 이 지표를 사용하여 다음을 수행할 수 있습니다.

* 해당 기간 동안 [!DNL Target]이(가) 얼마나 활발하게 사용되었는지 이해합니다.
* 개인화 및 테스트 노력의 전체 규모를 측정합니다.

**[!UICONTROL Activities live 또는 modified]** 지표는 선택한 기간 내에 live, 생성 또는 수정된 조직의 총 활동 수를 나타냅니다. 이 지표를 사용하여 다음을 수행할 수 있습니다.

* [!DNL Target] 활동 라이브러리의 전체 크기와 사용 중인 활동 수를 이해합니다.

* 실험 및 개인화 프로그램의 장기적인 성장을 추적하십시오.

**[!UICONTROL 종료된 활동]** 지표는 선택한 시간 범위 동안 완료 또는 중지 날짜에 도달한 활동 수를 나타냅니다. 이 지표를 사용하여 다음을 수행할 수 있습니다.

* 해당 기간 동안 얼마나 많은 활동이 종료되었는지 파악합니다.
* 시간에 따른 완료 볼륨을 추적합니다.

**[!UICONTROL 게시된 활동]** 지표는 선택한 시간 범위 동안 게시된 활동 수를 자세히 설명합니다. 활동은 처음 라이브되면 게시된 것으로 간주됩니다. 활동이 라이브로 만들어졌다가 중지되었다가 다시 라이브로 만들어지는 경우, 이 지표에서는 첫 번째 발생만 계산됩니다. 이 지표를 사용하여 다음을 수행할 수 있습니다.

* 얼마나 많은 새 활동이 시작되었는지 측정합니다.
* 활동 생성 및 게시 속도에 대해 이해합니다.

### 활동 유형 분류

![](assets/insights-5.png)

**[!UICONTROL 활동 유형]** 차트는 다음을 포함하여 선택한 시간 범위 동안의 유형별 라이브 활동 분포를 보여 줍니다.

* **[!UICONTROL A/B 테스트]**
* **[!UICONTROL 경험 타기팅]**
* **[!UICONTROL 추천]**
* **[!UICONTROL Automated Personalization]**
* **[!UICONTROL 다변량 테스트]**

이 차트를 사용하여 조직에서 가장 많이 사용하는 [!DNL Target] 기능을 식별하고 실행하는 활동 유형의 범위를 넓힐 수 있는 기회를 포착합니다.

### A/B 테스트 지표

![](assets/insights-6.png){align="center"}

이 섹션에서는 특히 **[!UICONTROL A/B 테스트]** 활동과 관련된 사용을 강조합니다.

**[!UICONTROL 총 라이브 A/B 테스트 활동]** 지표는 선택한 시간 범위 동안 특정 시점에 라이브되었던 **[!UICONTROL A/B 테스트]** 활동 수를 보여줍니다.

**[!UICONTROL 게시된 총 A/B 테스트 수]**&#x200B;는 선택한 시간 범위 동안 게시된 **[!UICONTROL A/B 테스트 수]**&#x200B;를 표시합니다.

이 지표를 사용하여 A/B 테스트가 사용되는 빈도를 이해하고 시간 경과에 따른 실험 볼륨 및 채택을 추적합니다.

### 시간 경과에 따른 활동 {#activities-over-time}

![](assets/insights-7.png){align="center"}

**[!UICONTROL 시간 경과에 따른 활동]** 그래프는 실험 프로그램에서 트렌드, 스파이크 또는 조용한 기간을 식별할 수 있도록 선택한 시간 범위에서 만들어지고 수정되고 게시된 활동의 수를 추적합니다.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-insights-dashboard.md}}
