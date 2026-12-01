---
keywords: faq;자주 묻는 질문;analytics for target;a4T;상승도;ad hoc;report builder;신뢰도
description: Analytics for [!DNL Target] (A4T)을(를) 사용할 때 상승도 및 신뢰도에 대한 질문에 대한 답변을 찾아보십시오. A4T를 통해 [!DNL Target]개 활동에 대한 Analytics 보고를 사용할 수 있습니다.
title: 상승도 및 신뢰도 - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 4%
---
# 상승도 및 신뢰도 - A4T FAQ {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Analytics]이(가) [!DNL Target]&#x200B;(A4T)의 보고 소스로 사용될 때의 상승도 및 신뢰도에 대한 FAQ에 대한 답변을 알아보세요.

>[!ENDSHADEBOX]

이 페이지는 [!DNL Adobe Analytics]이(가) [!DNL Adobe Target]의 보고 소스로 사용될 때(A4T) 상승도 및 신뢰도에 대해 자주 묻는 질문에 대한 답변을 제공합니다.

+++ A4T에 대한 오프라인 계산

A4T에 대해 오프라인 계산을 수행할 수 있지만 [!DNL Analytics]에서 데이터 내보내기를 수행하는 단계가 필요합니다. 자세한 내용은 [A/Bn 테스트의 통계 계산](/help/main/c-reports/statistical-methodology/statistical-calculations.md)을 참조하십시오.

+++

+++ 상승도 및 신뢰도 계산 방법

**상승도**&#x200B;는 제어 페이지의 결과와 성공적인 테스트 변형 간의 퍼센트 차이입니다.

**신뢰도**&#x200B;은(는) 백분율로 표현된 확률로서 `1 - p-value`과(와) 같습니다. 여기서 `p-value`은(는) t-테스트에서 계산됩니다. 자세한 내용은 [A/Bn 테스트의 통계 계산](/help/main/c-reports/statistical-methodology/statistical-calculations.md)을 참조하십시오.

+++

+++ 계산된 지표에서 상승도 및 신뢰도를 사용할 수 없음

계산된 지표는 현재 상승도 및 신뢰도 함수에서 지원되지 않습니다. [!DNL Analytics]은(는) 방문자 수준이 아닌 집계 수준에서 지표를 계산합니다. 특히 신뢰도는 방문자 수준의 계산입니다.

상승도 및 신뢰도에서 계산되지 않는 (표준) 이벤트가 지원됩니다. 상승도 함수에서 분자가 됩니다. 분자는 계산 자체가 될 수 없습니다. 분모는 표준화 지표(노출 횟수, 방문 횟수 또는 방문자 수)입니다. 표준 이벤트의 일부 예에는 주문, 매출, 활동 전환, 사용자 지정 이벤트 1-1000 등이 포함됩니다. 전환율(주문/방문자) 및 RPV(매출/방문자)와 같은 일반적인 최적화 지표는 상승도와 신뢰도에서 지원됩니다.

지원되지 않는 지표 또는 사용 사례의 예는 다음과 같습니다.

* 평균 주문 가격(방문자당 매출/주문 수). AOV는 숫자가 계산된 지표이므로 지원되지 않습니다. 대신 AOV에 영향을 주는 두 가지 지표인 방문자당 매출 및 전환율을 고려하는 것이 좋습니다.
* 표준 이벤트의 합계인 계산된 지표. 예를 들어 10개의 서로 다른 리드 양식을 10개의 개별 이벤트에서 추적한 다음 함께 추가하여 총 리드 제출을 가져올 수 있습니다. 이러한 이벤트를 추적하는 데 권장되는 방법은 [!DNL Analytics]에서 단일 잠재 고객 제출 이벤트를 구현한 다음 eVar을 사용하여 잠재 고객 양식 유형을 수집하는 것입니다. 이 방법에서는 변수가 더 적게 필요하며 상승도 및 신뢰도 함수에서 단일 리드 제출 지표를 사용할 수 있습니다.

+++

+++ A4T의 신뢰도 계산

[!DNL Adobe Analytics]은(는) 모든 지표를 바이너리가 아닌 것으로 취급하므로 일반 t-테스트에서 바이너리 지표를 사용하는 것과 다른 방식으로 신뢰도 및 p-값을 계산합니다. 특히, A4T에서 사용하는 계산은 각 사용자가 연속적인 지표 결과(각 사용자에 대해 1이나 0이 아님)를 가질 수 있도록 하므로 각 경험에 대한 분산(또는 관련, 표준 편차)이 적절하게 계산되어야 합니다. 예외적인 주문은 고려되지 않습니다. 또한 신뢰도 계산은 여러 오퍼에 대해 Bonferroni 수정을 적용하지 않습니다.

+++

+++ Ad Hoc Analysis 및 Report Builder의 상승도와 신뢰도

상승도와 신뢰도는 Ad Hoc Analysis 또는 Report Builder에서 작동하지 않으며 연속 변수에 대해 수동으로 계산할 수 없습니다. 이진 지표에 대해 수동으로 계산할 수 있습니다.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
