---
keywords: Target;보고서;보고서 설정;예외적인 주문;예외적인 값
description: 예외적인 몇 가지 주문이 활동 결과에 영향을 주지 않도록 Adobe [!DNL Target]의 보고서에 영향을 주지 않도록 예외적인 값을 제외하는 방법에 대해 알아봅니다.
title: 보고서에서 예외적인 값을 제외하려면 어떻게 합니까?
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 3%
---
# 예외적인 값 제외 {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Adobe Target] 보고서에서 예외적인 순서 값에 플래그를 지정하는 방법과 보고서 데이터에서 제외하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

예외적인 값을 제외하면 일부 예외적인 주문이 [!DNL Adobe Target] 보고서의 활동 결과에 영향을 주지 않습니다. 특이한 주문의 예로는 개인 유니폼을 사는 개인 쇼핑객과 반대로 팀 전체의 유니폼을 사는 코치가 있다.

>[!NOTE]
>
>**[!UICONTROL 예외적인 값 제외]** 플래그는 **[!UICONTROL 매출]** 및 **[!UICONTROL 참여]** 지표 유형을 사용하는 활동에만 사용할 수 있습니다.

## 극값 플래그 지정 방법

[!DNL Target]은(는) 다음 규칙에 따라 예외적인 값에 자동으로 플래그를 지정합니다. 보고서에서 플래그가 지정된 값을 표시하거나 제외할 수 있습니다.

* 활동이 1시간 동안 실행되거나 15개의 주문 중 먼저 오는 것을 받은 후에는 활동의 극값이 제외됩니다.
* 평균 주문 값보다 3 이상 표준 편차 이상인 경우 값이 극단적입니다. 계산에는 마지막 달의 데이터가 만들어지는 시간까지 사용됩니다.
* 플래그가 지정된 주문의 주문 값은 극값을 제외한 마지막 달의 평균 경험 주문 값으로 대체됩니다. **[!UICONTROL 주문 세부 사항]** 보고서 및 일일 결과를 위한 CSV 다운로드에서도 주문이 예외적인 것으로 표시됩니다.

## 필터 사용 시기

이 필터는 RPV에서 특히 유용합니다. RPV는 전환율과 평균 주문 값을 결합하며, 이는 종종 두 지표의 변동성을 노출합니다. RPV를 사용하는 경우 주문이 정상적으로 배포되지 않은 것으로 나타나면 극단적인 주문 필터를 적용하면 더 정상적인 결과가 나올 수 있습니다.

## 보고서에서 예외적인 값 제외

활동의 보고서 설정에서 **[!UICONTROL 예외적인 값 제외]** 전환을 켭니다.

1. **[!UICONTROL 매출]** 또는 **[!UICONTROL 참여]** 지표 유형의 활동을 열고 **[!UICONTROL 보고서]** 탭을 클릭합니다.
1. **[!UICONTROL 보고서 설정]**( ![보고서 설정 아이콘](/help/main/assets/icons/Setting.svg) ) 아이콘을 클릭하여 **[!UICONTROL 설정]** 대화 상자를 엽니다.

   예외적인 값 제외 토글이 있는 ![설정 대화 상자](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. 원하는 대로 **[!UICONTROL 예외적인 값 제외]** 토글을 켜거나 끄기로 설정합니다.
1. **[!UICONTROL [저장]]**&#x200B;을 클릭합니다.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
