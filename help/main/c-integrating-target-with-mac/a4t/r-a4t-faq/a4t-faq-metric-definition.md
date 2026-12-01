---
keywords: faq;자주 묻는 질문;analytics for target;a4T;지표;지표 정의
description: 지표 정의 및 Analytics for [!DNL Target] (A4T) 사용에 대한 질문에 대한 답변을 찾아보십시오. A4T를 통해 [!DNL Target]개 활동에 대한 Analytics 보고를 사용할 수 있습니다.
title: 지표 정의 - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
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
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 10%
---
# 지표 정의 - A4T FAQ {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**이 페이지에서:** [!DNL Analytics]이(가) [!DNL Target]의 보고 소스로 사용되는 경우(A4T) 지표 정의에 대해 자주 묻는 질문에 대한 답변을 알아보세요.

>[!ENDSHADEBOX]

이 페이지는 [!DNL Adobe Analytics]이(가) [!DNL Adobe Target]의 보고 소스로 사용될 때(A4T) 지표 정의에 대해 자주 묻는 질문에 대한 답변을 제공합니다.

+++ 활동 멤버십 만료

활동의 기본 만료일은 방문자와 활동의 마지막 상호 작용 후 90일입니다. 방문자의 작업은 방문자가 활동을 다시 보지 않더라도 그때까지 활동에서 계산됩니다. 이 설정은 필요한 경우 Client Care에서 조정할 수 있습니다. 이 설정값은 모든 활동에 적용되지만 하나의 사례에 맞게 조정하지 않아야 합니다.

+++

+++ 목표 지표에 대한 고급 설정에 액세스할 수 없음

[!DNL Analytics]을(를) 보고 소스로 사용(A4T)하는 활동에는 **[!UICONTROL 고급 설정]** 옵션을 사용할 수 없습니다.

A4T를 사용하는 활동의 경우 목표 지표는 항상 **[!UICONTROL 증분 카운트 및 사용자를 활동에 유지]** 및 **[!UICONTROL 노출 시마다]** 설정을 사용합니다. 이러한 설정은 *구성할 수 없습니다*.

비 A4T 활동의 경우 [고급 설정 옵션](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B)에서 성공 측정 방법을 관리합니다. 옵션에는 종속성 추가, 활동에 사용자를 유지할지 사용자를 제거할지 선택, 참가자 당 한 번 또는 노출 시마다 지표를 계산할지 여부가 포함됩니다. 아래와 같이 수직 줄임표 > **[!UICONTROL 고급 설정]**&#x200B;을 클릭하여 A4T가 아닌 활동에서 **[!UICONTROL 고급 설정]** 옵션에 액세스합니다.

![고급 설정](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ 계산된 지표 및 SiteCatalyst:Event mbox

계산된 지표는 세그먼트 또는 수학 계산에서 파생된 사용자 지정 지표를 생성합니다. 이전에는 `evar27=shoes`이고 이벤트는 `purchase`인 `SiteCatalyst:Event` mbox가 사용되었습니다. 이제 세그먼트가 `evar27=shoes`인 위치에 만들어진 다음 이벤트가 `purchase`인 위치에 계산된 지표가 만들어지고 세그먼트가 적용됩니다. 이러한 지표는 활동이 진행 중인 후에도 언제든지 만들 수 있습니다. 그런 다음 [!DNL Analytics]의 모든 보고서에서 사용할 수 있습니다.

+++

+++ 여러 캠페인에 대한 전환 속성

예. &quot;전체 할당&quot; 설정을 사용하는 경우 A4T는 전환을 여러 캠페인에 기여합니다.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
