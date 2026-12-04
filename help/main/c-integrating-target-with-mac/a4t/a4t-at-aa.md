---
keywords: a4t;A4T;Analytics를 Target의 보고 소스로 사용;Analytics를 Target으로 사용
description: '[!DNL Analytics]을(를) 보고 원본(A4T)으로 사용하는 [!DNL Target]에서 [!UICONTROL 자동 할당] 및 [!UICONTROL 자동 타겟] 활동을 만드는 방법을 알아봅니다.'
title: '[!UICONTROL 자동 할당] 및 [!UICONTROL 자동 타겟] 활동에 대한 A4T 지원'
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 4%
---
# [!UICONTROL 자동 할당] 및 [!UICONTROL 자동 타겟] 활동에 대한 A4T 지원 {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Analytics]을(를) 보고 원본(A4T)으로 사용하는 **[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]** 활동을 설정하는 방법, 지원되는 목표 지표 및 적용되는 제한 사항에 대해 알아봅니다.

>[!ENDSHADEBOX]

A4T([Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md))로 알려진 [!DNL Adobe Target]-to-[!DNL Adobe Analytics] 통합은 **[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]** 활동을 지원합니다. A4T 통합을 통해 다음과 같은 작업을 수행할 수 있습니다.

* [자동 할당](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) multi-armed bandit 기능은 트래픽을 승리 경험으로 유도합니다.
* [자동 타겟](/help/main/c-activities/auto-target/auto-target-to-optimize.md) 앙상블 머신 러닝 알고리즘에서 각 방문자에 대해 최상의 경험을 선택합니다. **[!UICONTROL 자동 타겟]**&#x200B;은(는) [!DNL Adobe Analytics] 목표 지표와 [!DNL Adobe Analytics]의 보고 및 분석 기능을 사용하는 동안 각 사용자의 프로필, 동작 및 컨텍스트를 기반으로 최상의 경험을 선택합니다.

## 시작하기 전에 {#before-you-begin}

A4T는 A/B 테스트 및 경험 타깃팅 활동과 함께 사용할 수 있도록 [구현되어야 합니다](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). `analyticsLogging = client_side`을(를) 사용하는 경우 `sessionId` 값도 [!DNL Analytics]에 전달해야 합니다. 자세한 내용은 [Analytics for Target(A4T) 보고](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=ko){target=_blank}를 참조하십시오.

## 활동 설정 {#set-up-activity}

다음 단계에서는 [!DNL Analytics]을(를) 보고 소스로 사용하는 **[!UICONTROL 자동 할당]** 또는 **[!UICONTROL 자동 타겟]** 활동을 만듭니다.

1. [**[!UICONTROL A/B 테스트 만들기]** 활동](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)을 만드는 동안 **[!UICONTROL 타깃팅]** 페이지에서 **[!UICONTROL 트래픽 할당]** 컨트롤을 클릭한 다음 오른쪽 창에서 **[!UICONTROL 최상의 경험에 자동 할당]** 또는 **[!UICONTROL 개인화된 경험에 대한 자동 타깃팅]**&#x200B;을 선택하십시오.

   ![트래픽 할당 메서드 설정](/help/main/c-activities/assets/auto-target.png)

   메서드에 대한 자세한 내용은 [[!UICONTROL 자동 할당] 개요](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) 및 [자동 타겟 개요](/help/main/c-activities/auto-target/auto-target-to-optimize.md)를 참조하십시오. 단계별 지침은 [자동 할당 활동 만들기](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md) 및 [자동 타겟 활동 만들기](/help/main/c-activities/auto-target/create-auto-target.md)를 참조하십시오.

1. **[!UICONTROL 목표 및 설정]** 페이지에서 **[!UICONTROL 보고 Source]**&#x200B;에 대해 **[!UICONTROL Adobe Analytics]**&#x200B;을(를) 선택한 다음 최적화 목표에 해당하는 회사와 보고서 세트를 선택합니다.

   ![목표 및 설정 페이지의 Source 보고 섹션](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. 추적 서버와 샌드박스를 지정합니다.

1. **[!UICONTROL 기본 목표]** 지표를 선택하십시오. 지표 유형에 대해서는 [지원되는 목표 지표](#supported)를 참조하십시오.

   * [!DNL Adobe Target]을(를) 사용하여 최적화 목표를 지정하려면 **[!UICONTROL 전환]**&#x200B;을(를) 선택하십시오.
   * [!DNL Analytics] 지표를 최적화 목표로 사용하려면 **[!UICONTROL Analytics 지표 사용]**&#x200B;을 선택한 다음 [!DNL Analytics]에서 지표를 선택하십시오. 기본 [!DNL Analytics] 전환 지표 또는 [!DNL Analytics] 사용자 지정 이벤트를 사용할 수 있습니다.

1. 활동을 저장하고 활성화합니다.

   **[!UICONTROL 자동 할당]**&#x200B;은(는) 선택한 지표를 사용하여 활동을 최적화하여 방문자를 목표 지표를 최대화하는 경험으로 유도합니다. **[!UICONTROL 자동 타겟]**&#x200B;은(는) 선택한 지표를 사용하여 활동을 최적화하여 방문자를 개인화된 최상의 경험으로 유도합니다.

1. **[!UICONTROL 보고서]** 탭을 사용하여 선택한 [!DNL Adobe Analytics] 지표로 활동 보고를 봅니다. 데이터를 더 자세히 분석하고 보고 데이터를 세그먼트화하려면 **[!UICONTROL Analytics에서 보기]**&#x200B;를 클릭하십시오.

## 지원되는 목표 지표 {#supported}

**[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]**&#x200B;에 대한 **[!UICONTROL A4T]**&#x200B;에서는 다음 지표 유형을 최적화를 위한 기본 목표 지표로 사용할 수 있습니다.

* 전환 지표 [!DNL Adobe Target]개
* 전환 지표 [!DNL Adobe Analytics]개
* [!DNL Adobe Analytics]개의 사용자 지정 이벤트

>[!NOTE]
>
>**[!UICONTROL Analytics 지표 사용]**&#x200B;을 선택한 후 **[!UICONTROL 고유 방문자 전환율 최대화]**&#x200B;를 선택하여 사용 가능한 [!DNL Adobe Analytics] 전환 지표를 보고 **[!UICONTROL 방문자당 지표 값 최대화]**&#x200B;를 선택하여 [!DNL Adobe Analytics]개의 사용자 지정 이벤트를 살펴보십시오.

**[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]** 활동에 **[!UICONTROL A4T]**&#x200B;을(를) 사용할 때 [!DNL Target]에서는 이항 이벤트 또는 연속 이벤트를 기반으로 지표를 허용합니다.

| 지표 유형 | 설명 | 예 |
|---|---|---|
| 이항 이벤트를 기반으로 한 지표 | 이항 이벤트가 발생하거나 발생하지 않습니다. 이러한 이벤트를 베르누이, 이진 또는 이산 이벤트라고도 합니다. | 클릭, 전환, 순서 |
| 연속 이벤트를 기반으로 한 지표 | 이러한 지표를 비이항 또는 비베르누이 지표라고도 합니다. | 매출, 주문한 제품 수, 세션 기간, 세션의 페이지 보기 수 |

### 지원되지 않는 지표 {#unsupported-metrics}

>[!IMPORTANT]
>
>[!DNL Adobe Target Standard/Premium] 22.15.1 릴리스(2023년 3월 8일 및 9일)부터 [!DNL Target]은(는) 현재 지원되지 않는 지표(다음 표에 나열됨)를 사용하여 기존 활동을 계속 지원합니다. 2023년 9월 9일 이후에는 이러한 지표가 기존 활동에서 더 이상 지원되지 않으며, 지원되지 않는 지표를 사용하는 모든 활동이 중단되어 기존 활동이 새 동작으로 강제 마이그레이션됩니다.

+++ [!UICONTROL 자동 할당] 활동에 미치는 영향

| 지표 이름 | 다음에서 더 이상 지원되지 않음: |
| --- | --- |
| **[!UICONTROL averagepagedepth]** | 전환율, 지표 값 최대화 |
| **[!UICONTROL averagetimespentonsite]** | 전환율, 지표 값 최대화 |
| **[!UICONTROL 바운스레이트]** | 전환율, 지표 값 최대화 |
| **[!UICONTROL 바운스]** | 전환율, 지표 값 최대화 |
| **[!UICONTROL 항목]** | 전환율, 지표 값 최대화 |
| **[!UICONTROL 종료]** | 전환율, 지표 값 최대화 |
| **[!UICONTROL 페이지 보기]** | 지표 값 최대화 |
| **[!UICONTROL 다시 로드]** | 지표 값 최대화 |
| **[!UICONTROL 방문자]** | 전환율, 지표 값 최대화 |
| **[!UICONTROL 방문]** | 지표 값 최대화 |

+++

+++ [!UICONTROL 자동 타겟] 활동에 미치는 영향

| 지표 이름 | 다음에서 더 이상 지원되지 않음: |
| --- | --- |
| **[!UICONTROL cartremovals]** | 지표 값 최대화 |
| **[!UICONTROL 페이지 보기]** | 지표 값 최대화 |
| **[!UICONTROL 방문자]** | 전환율, 지표 값 최대화 |
| **[!UICONTROL 방문]** | 지표 값 최대화 |

+++

## 제한 사항 및 참고 사항 {#limitations}

일부 제한 사항과 메모는 **[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]** 활동에 모두 적용됩니다. 다른 제한 사항 및 참고는 한 활동 유형 또는 다른 활동 유형에 적용됩니다.

### 자동 할당 및 자동 타겟 {#both}

* [!DNL Adobe Analytics]이(가) **[!UICONTROL 자동 할당]** 또는 **[!UICONTROL 자동 타겟]**&#x200B;의 보고 소스인 경우 보고서는 항상 [!DNL Analytics]에서 확인해야 합니다.
* 활동이 활성화된 후에는 보고 소스를 [!DNL Analytics]에서 [!DNL Target]&#x200B;(으)로 변경하거나 반대로 변경할 수 없습니다.
* 계산된 지표는 기본 목표 지표로 지원되지 않지만, 사용자 지정 이벤트를 대신 기본 목표 지표로 선택하여 의도된 결과를 얻을 수 있는 경우가 많습니다. 예를 들어 &quot;방문자당 양식 완료&quot;와 같은 지표에 최적화하려면 &quot;양식 완료&quot;에 해당하는 사용자 지정 이벤트를 기본 목표 지표로 선택합니다. [!DNL Target]은(는) 트래픽 분포가 균일하지 않기 때문에 표준화를 수행하기 위해 계산된 지표가 필요하지 않도록 방문별로 전환 지표를 자동으로 표준화합니다.

### 자동 할당 {#aa}

+++ 교육 빈도

**[!UICONTROL 자동 할당]** 모델은 평소대로 매시간 계속 교육됩니다.

+++

+++ 속성 모델

[!DNL Target]은(는) A4T를 사용하는 **[!UICONTROL 자동 할당]** 활동에 대해 [!DNL Adobe Analytics] 기본 속성 모델을 사용합니다.

+++

+++ 신뢰도

**[!UICONTROL 자동 할당]** 활동에서 사용하는 신뢰 수식이 [!DNL Adobe Analytics] **[!UICONTROL A4T]** 패널에 기본적으로 표시되는 수식과 다릅니다. [여기에 설명된 대로](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)**[!UICONTROL 자동 할당]**&#x200B;은(는) 일반 **[!UICONTROL A/B 테스트]** 활동보다 더 보수적인 신뢰 구간을 사용합니다. 이러한 보수적 신뢰 수준은 자료에서의 반복된 평가(peeks)를 보완한다. 따라서 [!DNL Adobe Analytics]의 기본 보고서에 **[!UICONTROL 자동 할당]** 알고리즘이 사용하는 간격보다 좁은 신뢰 구간이 표시됩니다. 알고리즘이 선호하는 경험은 더 고유한 방문자를 수신하는 경험에서 결정할 수 있습니다.

+++

+++ 우승자 상태

현재 [!DNL Analysis Workspace]의 **[!UICONTROL A4T]** 패널에서 [&quot;아직 우승자 없음&quot; 및 &quot;우승자&quot; 배지](/help/main/c-activities/automated-traffic-allocation/determine-winner.md)를 사용할 수 없습니다. 같은 보고서를 [!DNL Target]에서 볼 때도 이 배지를 사용할 수 없습니다. A4T를 사용하는 **[!UICONTROL 자동 할당]** 활동에 대한 [!DNL Target] 보고서에 표시된 우승자 &quot;별&quot; 배지는 무시해야 합니다. 이 배지는 **[!UICONTROL 자동 할당]**&#x200B;에서 사용하는 계산이 아니라 일반 신뢰도 계산을 반영합니다.

+++

### 자동 타겟 {#at}

+++ 교육 빈도 및 데이터 지연

**[!UICONTROL 자동 타겟]** 모델은 평소처럼 24시간마다 계속 교육합니다. 그러나 [!DNL Analytics]에서 가져온 전환 이벤트 데이터는 6시간에서 24시간 더 지연됩니다. 따라서 [!DNL Target]의 트래픽 분포는 [!DNL Analytics]에 기록된 최신 이벤트를 추적합니다. 이러한 지연은 활동이 처음 활성화된 후 처음 48시간에서 가장 큰 영향을 미칩니다. 5일이 경과하면 활동 성능이 [!DNL Analytics] 전환 동작을 더 가깝게 미러링합니다.

대부분의 트래픽이 활동 후 처음 5일 이내에 발생하는 단기 활동에는 **[!UICONTROL 자동 타겟]** 대신 **[!UICONTROL 자동 할당]**&#x200B;을 사용하는 것이 좋습니다.

+++

+++ 세션 길이

[!DNL Analytics]이(가) **[!UICONTROL 자동 타겟]** 활동의 데이터 소스인 경우 6시간이 지나면 세션이 종료됩니다. 6시간 후에 발생하는 전환은 계산되지 않습니다.

자세한 내용은 [속성 모델 및 전환 확인 기간](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=ko)을 참조하십시오.

+++

## 자습서 {#tutorials}

[!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]**&#x200B;에서는 광범위한 분석 기능을 제공하지만 **[!UICONTROL 자동 할당]** 및 **[!UICONTROL 자동 타겟]** 활동을 올바르게 해석하려면 기본 **[!UICONTROL Analytics for Target]** 패널을 약간 수정해야 합니다. 실험 활동(수동 A/B 및 **[!UICONTROL 자동 할당]**)과 개인화 활동(**[!UICONTROL 자동 타겟]**) 간의 차이로 인해 수정해야 합니다. 다음 각 튜토리얼에서는 [!DNL Analysis Workspace]의 활동을 분석하기 위한 권장 수정 사항을 안내합니다.

| 활동 유형 | 튜토리얼 |
|---|---|
| **[!UICONTROL 자동 할당]** | [자동 할당 활동을 위해 Analysis Workspace에서 A4T 보고서를 설정하는 방법](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=ko-KR){target=_blank} |
| **[!UICONTROL 자동 타깃팅]** | [자동 타겟 활동을 위해 Analysis Workspace에서 A4T 보고서를 설정하는 방법](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=ko-KR){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
