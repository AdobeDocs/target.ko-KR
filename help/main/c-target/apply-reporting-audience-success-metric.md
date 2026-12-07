---
keywords: 타기팅;대상자;보고;성공 지표
description: '[!DNL Adobe Target]에서 사용자를 보고 대상이 될 수 있는 성공 지표를 선택하는 방법을 알아봅니다.'
title: 성공 지표에 보고 대상을 적용할 수 있습니까?
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 6%
---
# 성공 지표에 보고 대상자 적용 {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**이 페이지에서:** 보고 대상자를 성공 지표에 적용하여 보고 시 선택한 활동 지점부터 해당 대상자에 대한 데이터가 표시되도록 하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

모든 활동에 대해 **[!UICONTROL 적용 대상]** 드롭다운 목록은 성공 지표에 대상을 적용하여 지표에 도달한 후 및 후속 작업에 대해 보고 번호를 볼 수 있도록 합니다. 예를 들어 활동은 홈 페이지에서 들어와 전환 페이지에 도달한 모든 방문자를 타겟팅합니다. 전환하기 전에 장바구니에 50달러 이상을 추가한 방문자를 자세히 살펴보려면 해당 시점에 도달한 성공 지표에 대상을 적용하십시오.

![success_metric 이미지](assets/success_metric.png)

## 대상자가 적용되는 위치 선택 {#applied-at}

**[!UICONTROL 적용 시간]** 드롭다운 목록에는 세 가지 범주가 있을 수 있습니다. 각 카테고리는 방문자가 도달해야 하는 mbox에 해당합니다.

| 카테고리 | 방문자는 다음에 도달해야 합니다. |
| --- | --- |
| 활동에 대한 모든 방문자 | 활동의 시작 페이지에 있는 mbox |
| 활동의 특정 단계에 도달한 방문자만 | 활동 중간 지점을 정의하는 mbox |
| 전환에 도달하는 방문자만 | 활동 종료 시 전환 mbox |

>[!NOTE]
>
>[성공 지표](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)는 활동에 대해 구성된 경우에만 사용할 수 있습니다. 성공 지표가 정의되지 않은 경우 드롭다운 목록에는 **[!UICONTROL 캠페인 항목]**&#x200B;과 **[!UICONTROL 전환]**, 두 가지 옵션만 표시됩니다.

## 대상자가 데이터를 필터링하는 방법 {#how-it-filters}

지표는 활동 정의에서 순서대로 고려되며 **[!UICONTROL 기본 목표]**&#x200B;가 마지막입니다. 대상이 적용되는 지표에서 시작하는 성공 지표만 대상에 의해 세그먼트화된 보고 데이터를 표시합니다. 앞에 오는 성공 지표는 대상자로 세그먼트화되지 않고 모든 방문자 데이터를 표시합니다.

예를 들어 성공 지표1, 성공 지표2, 성공 지표3 및 기본 목표가 있는 활동을 고려해 보십시오. 보고 Audience1은 &quot;시작&quot;에 설정되고 보고 Audience2는 성공 지표2에 설정됩니다. 대상자는 다음과 같이 보고 데이터를 필터링합니다.

|  | 방문자 수 | 성공 지표1 | 성공 지표2 | 성공 지표3 | 기본 목표 |
|---|---|---|---|---|---|
| Audience1 | 적용됨 | 적용됨 | 적용됨 | 적용됨 | 적용됨 |
| Audience2 | 적용되지 않음 | 적용되지 않음 | 적용됨 | 적용됨 | 적용됨 |

## 보고에서 세그먼테이션 보기 {#view-segmentation}

보고에서 세분화를 보려면 활동 보고서의 **[!UICONTROL 대상]** 드롭다운 목록에서 원하는 대상을 선택하십시오.

![reporting_audience_dropdown 이미지](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
